---
title: 'Putting a Human in the Loop: Review Layer for Content Decomposition'
metaDesc: 'How I used Sanity Studio, a separate dataset, and Content Releases to review AI decisions while migrating a Confluence knowledge base.'
date: 'December 28, 2026'
tags:
  - ai
  - sanity
  - content-modeling
  - migration
  - engineering
---

![Confluence-to-Sanity migration pipeline](/images/migration-pipeline-flow.png)

Moving content from one system to another is rarely the hard part. The hard part is changing its shape along the way.

I'm working on migrating a large internal knowledge base out of Confluence and into Sanity. It was written by different people, with no shared structure and no governance model. Page owners come and go. Anyone in the space can edit pages. The same information shows up on several pages, worded slightly differently each time.

The goal isn't to copy those pages into a CMS. It's to decompose them into structured, reusable content types like procedures, policies, requirements, and organizations, each with real references between them. That's a much harder problem. And it turned out that the most useful thing Sanity gave me wasn't where the content ends up. It was a place to review what the AI decided along the way.

## Why decomposition is hard

A Confluence page is not a document in the content-modeling sense. A single page might contain:

- An overview of a product or service
- Requirements that differ depending on the situation
- A step-by-step procedure
- Contact details for an outside vendor
- An embedded macro pulling in a section from a different page
- A screenshot, a couple of attachments, and a table whose columns don't quite line up

Decomposing that page means answering a lot of questions at once. How many content types does it hold? Is the vendor described on this page the same vendor that appears on dozens of other pages? Is this procedure a duplicate of another one, or a variant for a different situation? Which of these new documents should reference each other?

Now multiply that by hundreds or thousands of pages, processed in batches. Each decision affects the next one. A misclassification in one stage turns into a bad merge in the next, and then into a broken reference after that.

## The pipeline

To make this manageable, I built a six-stage pipeline. Each stage takes the previous stage's output as input and produces exactly what the next stage needs.

1. **Convert.** Read the Confluence HTML export, strip out navigation and Confluence UI artifacts, rewrite internal links, inventory attachments, and produce clean Markdown. This is the easy stage.
2. **Classify.** Split each page into planning units and have an LLM propose which independent, reusable documents the page contains. Scripts then verify complete block coverage, source order, and exact quoted spans, so nothing is silently dropped or invented. We use Jev, a decision model from TypeSafe, to verify document types and to flag content that should be excluded, like sensitive credentials that should never be migrated. Anything that can't be confidently identified falls back to a default content type.
3. **Deduplicate.** Exact matches (after normalization) merge automatically. For near matches, embeddings find close candidates of the same type, and Jev judges whether each pair is the same (merge them), a variant (keep both and relate them), or different (leave them alone). Merged records stay in the run for auditing.
4. **Relate.** Find connections between documents using shared source pages, Confluence links, and embedding similarity. Jev picks the specific reference field a relationship belongs in, such as the organization a requirement applies to or a related record.
5. **Map.** The LLM fills structured fields like headlines, phone numbers, requirements, and procedure steps. The canonical body is converted to Portable Text, and the original source Markdown is kept alongside it.
6. **Import.** Create a Sanity Content Release named after the migration run, upload referenced images, and write document versions into that release.

Nothing gets published automatically. Every import lands in a release, so the team can look at the whole batch together before any of it goes live.

## The real problem: business context

Every stage above uses models to propose what the content should become. What the models don't have is business context, and you need that to know whether content actually fits the type it was given.

Is this section really a requirement, or is it an exception that only applies to one group of customers? Are these two procedures really the same, or does the team that uses them treat them differently for a reason that isn't written down anywhere? Should a deprecated workaround be migrated at all?

A model will make these calls confidently whether or not it's right. So each stage needed a way to say: I'm not sure about this one, a person should look at it.

Jev makes that possible because it doesn't just return an answer. It returns a confidence score and a probability for every alternative it considered. The pipeline uses those scores to sort each decision into one of two groups. If a multiple-choice call, like which content type a section is, comes back under 60% confidence, it goes to a person. If a yes-or-no call, like "is this a duplicate?" or "should this be excluded?", lands anywhere between 30% and 70%, it also goes to a person. Everything else is accepted automatically and recorded.

That leaves the question of where those decisions should go. The obvious option was to build a review app: a database, a task queue, a UI, authentication, assignment, and an audit trail. That's a whole product to build, just to support a prototype.

I didn't build it. I used Sanity.

## A separate dataset for migration decisions

![Review tab showing the task queue beside the details of a selected decision](/images/migration-review-tab.png)

I created a second dataset in the same Sanity project called `migration-bucket`, used only for the migration process. It holds a single document type, `migrationDecision`. These documents never touch the production content dataset.

Each `migrationDecision` records everything a reviewer needs to make a call, and everything we'd need later to explain it:

- The run and stage it came from
- The question being asked, the model's proposal, and its confidence
- Every alternative the model considered, each with its own probability
- The source Markdown of the item, plus any extra context from the stage
- A status: `pending`, `approved`, `alternative`, `excluded`, `superseded`, or `recorded`
- Who it's assigned to, who assigned it, who decided it, and when
- A content hash of the item the decision was made about

That separation matters. Reviewers can approve, reject, and change decisions freely without any risk of polluting real content. If we throw away a run and start over, its decisions don't follow us into production. And the production dataset only ever receives content that has already been through review.

## Closing the loop between the pipeline and the Studio

The pipeline and the Studio talk to each other through that dataset. Each stage is a command, and the handoff works like this:

1. **Run a stage.** For example, `migrate classify --run <id>`. Every decision under the confidence threshold is published to `migration-bucket` as a pending `migrationDecision`, in a single transaction.
2. **Review in Studio.** Teammates pick up tasks, approve the proposal, choose a different alternative, or exclude the item.
3. **Pull the decisions.** `pull classify --run <id>` fetches every resolved decision for that stage and writes the reviewer's answers back into the stage's output.
4. **Run the next stage.** The pipeline refuses to start dedup while any item from classify is still pending, and it tells you how many items are blocking it.

That last rule is what makes this safe. Bad classifications can't quietly flow into deduplication, and bad merges can't quietly flow into relationships. Each stage starts from input a person has signed off on.

Because each stage only needs to know "what did people decide," the pipeline stays simple. Sanity handles the hard parts of a review system: storage, real-time updates, permissions, and history.

## A migration workspace inside the Studio

To make this usable for teammates who aren't engineers, I built a dedicated **Migration Review** workspace in our Studio using Sanity UI components. Studio supports multiple workspaces in one config, so this lives right next to our content workspace, under the same login, pointed at the migration dataset:

```ts
export default defineConfig([
  {
    name: 'default',
    title: 'Knowledge Base',
    basePath: '/content',
    projectId,
    dataset,
    plugins: [structureTool(), visionTool()],
    schema: {types: schemaTypes},
  },
  {
    name: 'migration-review',
    title: 'Migration Review',
    basePath: '/migration-review',
    projectId,
    dataset: 'migration-bucket',
    tools: [migrationReviewTool],
    schema: {types: migrationReviewSchemaTypes},
  },
])
```

That saved a huge amount of time. I didn't need to work out how to host a separate tool, handle sign-in, or give people access. If you have a Studio seat, you can see exactly what decomposition looks like for any run. The `migrationDecision` type is marked read-only in the standard document form, so every change goes through the review tool, where it's recorded properly.

### The Review tab

![Assigning tasks to team members](/images/migration-review-assign.png)

The Review tab is a task queue. Reviewers can filter by run, stage, status, and assignee ("Mine", "Unassigned", or "Anyone"), and they can select several tasks and bulk-assign them to a teammate. The list subscribes to changes in the dataset with the Sanity client's `listen` API, so when someone else claims or resolves a task, it updates for everyone without a refresh.

Selecting a task opens the details:

- **The question and the proposal.** For example, "Which content type is this section?" with the model's answer and its confidence.
- **Ranked alternatives.** Every option the model considered, sorted by probability, each with a confidence bar. Picking one records it as the answer.
- **Approve or exclude.** Approving accepts the model's proposal. Excluding drops the item from the migration, and requires a written reason.
- **An optional note** for anything the next reviewer should know.
- **The source content,** with a toggle between raw Markdown and a rendered view. In the map stage, procedure steps render as a readable numbered list.
- **Assignment.** Assign to me, assign to someone else, reassign, or unassign.

Two small guardrails go a long way. Every update uses Sanity's revision checks, so if two people act on the same task at once, the second one gets a "this task changed" warning instead of silently overwriting the first. And if you try to decide a task that's assigned to someone else, the Studio asks you to confirm first and records that it was decided by a non-assignee.

### The Audit tab

![Audit tab listing excluded items with stage, reason, and who decided](/images/migration-audit-tab.png)

Not every decision needs a person, but every decision should be explainable. The Audit tab lists everything that was removed or failed during a run: what the item was, which stage removed it, the outcome (`excluded`, `denied`, or `failed`), the reason, and who decided. "Who" might be a teammate, or it might be a hard-coded exclusion rule, Jev, the LLM, or the pipeline itself. The same entries are also written to an `audit.csv` file next to each run's output.

That audit trail is the part I care about most. In a migration like this, the worst outcome isn't a wrong decision, because those can be fixed. The worst outcome is content that disappeared and nobody can say why. With the Audit tab, every exclusion has a stage, a reason, and a name attached to it.

## Releases as the final review gate

The migration dataset covers decisions during the pipeline. Content Releases cover the output.

The import stage creates a release for each run, titled `Confluence migration: {run id}`, and writes every document into it as a version using the client's `createVersion` API. If a run is imported again, versions are replaced rather than duplicated. When a run references a document that an earlier run already imported, the pipeline doesn't overwrite it. It creates a version in the new release that only adds the new Confluence source pages to that document's metadata.

Reviewers can open the release and see the entire batch as it will appear in production. They can check content types, references, and Portable Text bodies in context, the same way an editor would, and compare each version against what's already published. Nothing reaches published content until someone decides the release is ready.

So the safety model has two layers:

1. The **migration dataset** is the safe place to review uncertain decisions.
2. **Releases** are the safe place to review the resulting content.

Neither one required me to build anything beyond the workspace UI.

## What surfacing decisions taught us about our content model

I expected the review workspace to catch bad model output. I didn't expect it to change how we think about our content model.

When every uncertain decision is in front of you, patterns show up quickly. If reviewers keep reclassifying the same kind of section, the problem probably isn't the model. The content type is probably wrong. If the model keeps falling back to the default type for a certain kind of content, we may be missing a type. If every other dedup call is a "variant," maybe those variants deserve their own structure.

Seeing the models' decisions in a real UI, next to the actual source content, started conversations we wouldn't have had otherwise:

- Are these content types actually useful for the people who will use them?
- Do any types need new fields, or should some fields be removed?
- Is there a different way to approach this kind of content entirely?

Having a human in the loop doesn't just make the migration more accurate. It's how we learn whether we modeled the content correctly in the first place.

## Where this is headed

This is still a prototype. Right now the pipeline runs locally, and we're working out how it should run at scale, likely somewhere like S3 plus Lambda, processing batches and tracking what's left. We're also still deciding how often decomposition should re-run as Confluence pages keep changing.

The core approach is already proving itself, though. The goal was never to let AI migrate our knowledge base on its own. The goal is to move Confluence content into Sanity without losing data, to classify it into content types that are actually useful, and to cut down the cleanup that would otherwise come after.

Models do the heavy lifting. People make the calls that need context. Sanity holds it together: the schema that defines what "structured" means, a separate dataset where decisions can be reviewed safely, a Studio workspace where the team can do the reviewing, and releases that keep anything from going live before it's ready.

If you're facing a migration of messy, unstructured content, my advice is not to build the review tool. You probably already have one.
