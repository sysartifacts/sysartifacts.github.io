Do you want to start an Artifact Evaluation (AE) process in an existing venue?
Did you get named AE chair but have no idea where to start?
This guide is for you!

This guide provides a detailed list of tasks grouped by deadline.
Some tasks can be done earlier than their corresponding deadline, such as preparing a feedback form early.

The goal of this guide is to enable you to spend your time trying out new things and improving the process, rather than reinventing each wheel as you discover the need for it.
And once you do improve things, submit a pull request to this guide so others can benefit from those improvements!

At the end of this guide are email templates for some of the tasks.

_This guide was compiled by Solal Pirelli based on experience co-chairing EuroSys and SOSP AEs, with contributions from Anjo Vahldiek-Oberwagner._


# Overall process

As a summary of the guide below, the process goes roughly as follows:
1. Set up the AE website and submission system, get self-nominations for evaluators, create a committee
2. Authors whose paper is accepted submit their artifact
3. Evaluators are assigned artifacts and start reviewing
4. Authors answer evaluator questions, particularly during the early evaluation period a.k.a. "kick the tires"
5. Evaluators decide whether to grant "functional" and "reproduced" badges
6. Authors who want the "Available" badge permanently archive their artifact
7. Final decisions are made, badges added to camera-ready versions


# General tip

As of 2026, there are three main issues you should be aware of:
1. Both artifact authors and evaluators use LLMs extensively, sometimes with questionable result
2. It is getting harder to get PhD students and early-career researchers to self-nominate as evaluators
3. There are many more industry people who self-nominate in the hope of using their service as evidence for skill-based visas such as the USA's EB-1A

You will receive _a lot_ of cold emails from visa hopefuls mentioned in point 3.
You probably want to set yourself a policy of having an easily-findable self-nomination form and not replying to any of these cold emails.

Some of the visa hopefuls do the job very well, which makes them worth having given point 2.
Others hope to put the absolute minimum amount of work necessary, sometimes below what is actually needed, sometimes not even learning what AE is and trying to evaluate the papers instead.


# As early as possible

## Contact the previous AE chairs

If you are chair for a venue that has had an AE already, send an email to the previous chairs to ask for any informal feedback from the previous iteration.
If you are doing the first AE for a venue, you can still contact the chairs of a previous AE in a similar area.

## Contact the PC chairs

Ask for the expected number of accepted papers, which will determine how many evaluations need to be performed and thus the size of the AE committee.
Count on 4 assigned reviews per artifact, so that even for the few papers with 2 missing reviews, you still have 2 to take a decision.

This is also a great opportunity to suggest AE-related changes to the call for papers if you have any,
which can be as simple as "remind authors to prepare their artifact and ask for permission if they need to share hardware well in advance".

## Contact the general chairs

Ask:
1. what restrictions there are on picking an AE committee, if any;
2. how many awards the AE committee is allowed to give, of which kind, and under which conditions; and
3. how to get a submission system up and running for the AE.

Typically you will give awards for best artifacts, possibly best reviewers, and potentially some form of "honorable mentions" for both categories.
You may need to form an explicit committee to decide on awards.

_This is also a good opportunity to push for artifact-related changes in the venue_.
For instance, should artifact submission be opt-out rather than opt-in? Should authors be required to at least provide a "data availability" statement in submissions? Your call.

## Contact the publication chairs

Ask what information they need from the AE process and in what format, typically a mapping from papers to badges.

If paper authors are expected to add the badges to their camera-ready versions themselves, ask for clear instructions to forward to authors.

Artifacts are typically handled differently from papers by publishers, thus the publication chairs themselves may not know and will have to ask, which takes time.

## Create a timeline

Create a timeline of activities and how they relate to the general paper deadlines (e.g., acceptance notification, camera-ready).
Below is a template timeline:

- Submission: 10 days after paper acceptance
- Early "kick the tires" phase: 1 week after submission
- Reviews due: 3 days before decisions are due
- Decisions: 3 days before the hard deadline of the venue for artifact decisions

## Create an evaluator self-nomination form

Ask at a minimum for:
- Email address
- Name
- Affiliation
- Whether they've done AE before (if you want to try and have at least one "senior" evaluator per artifact)
- Confirmation that they'll be available during the evaluation period

There is an infinite number of other questions you could ask on topics such as demographics or motivation,
but keep in mind that you need a large number of evaluators to spread the load, so you do not have to "weed out" applicants, quite the opposite.

The form must include the expected timeline, the evaluation workload, and general expectations from the evaluators.
This makes sure that they understand the commitment they make.

For venues that already did artifact evaluation, use past data to estimate the fraction of papers that will submit artifacts;
for venues that are doing artifact valuation for the first time, heavily overestimate and consider that at least 50% of papers will submit an artifact.

Each evaluator should receive at most 2 papers requiring a full evaluation. Past experience has shown that any higher number typically leads to low quality reviews or overworked evaluators.

## Pick a checklist for badges

Each badge that evaluators can grant should have a clear checklist of goals, some of which may be optional.
While the final decision is up to the evaluators and can be more nuanced than yes/no for each checklist item,
a checklist provides a solid base for decisions and explanations. This checklist should be communicated as early as possible to authors as well.

You can reuse [the EuroSys'27 one](https://sysartifacts.github.io/eurosys2027/badges#checklists).

## Set up a submission system

Past artifact evaluations have successfully used HotCRP.

Follow the instructions form your general chairs to set it up, as your venue likely has a deal with HotCRP.

Your submission form should include:
1. the title of the paper as it was submitted;
2. the ID of the paper as it was submitted;
3. the PDF of the paper as it was submitted;
4. which badges the authors apply for;
5. a link to the artifact, such as a GitHub repository (no need for a permanent archive for now, as the artifact will evolve); and
6. any additional comments, such as specific hardware that the evaluators need, or credentials for exotic hardware provided by the authors.

While you could offer a "submit artifact as a ZIP" option, this is in practice so rarely used that authors who need it could submit a private sharing link
if their artifact is not publicly available, or a private code repository with credentials provided in the additional comments.

**Important**: Review all HotCRP settings, and in particular ensure that:
1. authors can see reviews;
2. authors can exchange comments with reviewers;
3. authors can view reviews as soon as they are posted; and
4. under "Review", all "Can... see..." are set to "Yes"

## Set up a website

Use an existing website if possible, such as [sysartifacts.github.io](https://sysartifacts.github.io/) for systems. Look at previous AEs in the same field, as you can likely copy/paste most of the pages.
You will need:
1. an introduction, i.e., what is AE and why should people care;
2. a list of badges you will award and at a checklist for each;
3. a call for artifacts with specific deadlines;
4. a link to the submission system;
5. a list of committee members, which at this point is the list of chairs; and
6. a call for artifact evaluators, including the registration form link and specific internal AE deadlines.

The minimal set of deadlines is:
1. artifact submission;
2. an early "kick the tires" evaluation phase during which evaluators double-check they have everything necessary to evaluate;
3. review submission; and
4. author notification.

## Publicize your call for evaluators

Send it to Slack workspaces such as "CS Research & Practice",
lists of previous evaluators if you can get them from past chairs, social media, and any other place that has a lot of PhD students and early-career academics.

Monitor form submissions counts over time and ensure that you have enough to fill the committee with qualified members.

See the email template for past evaluators.

## Set up academic cloud/testbed projects

Two academic clouds are in common use for artifact evaluation: CloudLab and Chameleon Cloud.
Both are free to use, though the latter requires a PI in the US.

For CloudLab, apply to a start a project [here](https://cloudlab.us/signup.php),
see the tips regarding AEC use [here](https://docs.cloudlab.us/repeatable-research.html#%28part._aec%29),
and contact [Robert Ricci](https://ricci.io/) if you have questions.

For Chameleon, follow the steps [here](https://www.chameleoncloud.org/blog/2021/11/22/using-chameleon-for-artifact-evaluation/),
and contact [Kate Keahey](https://www.mcs.anl.gov/~keahey/) if you have questions.

Evaluators can be invited to join the project once they have created an account in the system.

Additionally, the [Fabric](https://portal.fabric-testbed.net/) programmable network infrastructure can be
used for artifacts with networking needs, and connects to a variety of research infrastructures including
HPC centers. See Fabric's [reproducibility documentation](https://learn.fabric-testbed.net/knowledge-base/reproducibility/)
and [sign up](https://portal.fabric-testbed.net/signup/1) for a free account. 


# At most a week before artifact submission

## Pick evaluators

See the self-nomination task above for advice on numbers.
Generally prefer academic candidates over pure industry people who are often only there to do a minimal job in hopes of a letter of recognition they can use for visa applications.
Artifact evaluation partly serves to introduce new folks to the broad research community, thus it is not a good idea to select only for experience or well-known affiliations.

**Set up a simple confirmation form** where people enter their email and name, so that you weed out folks who are no longer interested/available or who do not read their emails.
This will save you a lot of trouble compared to realizing you don't have enough evaluations later. Remember that randomness is not uniformly distributed, so if a fifth of people drop out,
you'll likely have a few artifacts with 0-1 reviews even as you'll have artifacts with 3-4 reviews.

Keep in mind that some venues have requirements for committees, you may need to get approval that the selected AEC is appropriately diverse.

See the email template.

## Notify evaluator candidates who were not chosen

See the email template.

## Remind authors to submit

Once papers have been accepted by the PC, get a list of the authors of accepted papers from the PC, and email them reminding them to submit their artifact.
You can also ask the PC chairs to do it in the paper acceptance email itself.
See the email template.


# Artifact submission deadline

## Set up a review form

You need:
1. which badges to award, _but not "Available" as it requires author input_;
2. a "yes / no" choice for nominating for the best artifact award if you have one;
3. a text field for comments to authors, encouraging evaluators to use the badge checklists directly and to add any remarks they deem necessary; and
4. a text field for comments to evaluators.

While you could ask for a lot more than this, the utility of additional details is questionable.
There is little need to "strongly" or "weakly" grant a badge.

## Split artifacts across chairs

Divide the papers into as many piles as there are chairs, and assign each chair a pile, such as using HotCRP tags. This way, tasks about artifacts can be parallelized.

## Assign artifact reviews

Try to spread the load across evaluators. Double-check that no evaluator gets assigned only to "low workload" badges such as "artifacts available".

## Notify evaluators

Notify all evaluators that the early "kick the tires" phase has started and tell them what is expected of them at this stage.
See the email template.

## Optional: Ask authors who did not submit

You could ask authors that did not submit an artifact why they made that choice,
which doubles as a last-minute reminder them that it is still possible to register an artifact even if chairs have to manually create a submission.
See the email template.


# During early evaluation

Each chair checks their assigned artifacts for problems.
This includes evaluators pointing out problems but not receiving author responses, and evaluators not having started their work.


# Early evaluation deadline

Notify all evaluators that the early "kick the tires" phase has ended, and tell them what is expected of them at this stage.
See the email template.


# A few times during the reviewing period

Each chair checks their assigned artifacts for problems, such as unresponsive authors or reviewers, and reacts accordingly, such as a "ping" comment for specific people.
Remind both evaluators and authors that the process must be fully finished by the decision deadline.

If you see any reviews that are so poor as to not be reasonable, notify the corresponding evaluators and apologize to the authors.
This can happen with the occasional evaluator who didn't realize they're supposed to evaluate the artifact and not the paper.

This is also a good opportunity to make a shortlist for a "best reviewer award" if you have one.

# Review submission deadline

## Finalize evaluation decisions

Look at each submission and see which ones have clear outcomes and which ones need discussion or have missing reviews.

Put some pressure on evaluators to finish their reviews and discuss conflicts ASAP, emailing them privately if a HotCRP @-mention does not trigger a quick answer.

## Ask authors to permanently archive their artifacts

Any submission requesting "Available" must provide a DOI for the permanently-archived final version of the artifact, typically using Zenodo or Figshare.
This includes a license so that the artifact is actually usable and does not default to copyright protections.

If authors do not reply within 24h, remind them on their submission thread with a comment.

See the email template.


# Decisions deadline

## Finalize badge decisions

Assign each submission a decision (e.g., "Available, Functional, Reproduced") and edit HotCRP settings to make decisions public.

## Finalize award decisions

Be liberal in the number of awards, especially if you have "best reviewer" awards as they are a great way to integrate newcomers into the research community.

## Communicate decisions to the publisher

Based on the initial communication with the publication chair or the publicizer, send the required information.
The requested information can range from an Excel table with paper names and badges (keep in mind that some papers change names between submission of AE and camera-ready deadline)
or metadata required to add to the ACM Digital Library.

(Repository to build metadata for ACM Digital Library at your own risk: [https://github.com/vahldiek/acmdl_artifact_metadata](https://github.com/vahldiek/acmdl_artifact_metadata))

## Publish the final AE committee list

Edit the AE "committee" page to add evaluator names and affiliations.
Include only evaluators who finished their reviews, of course.

## Write a report

Add a public "chairs' report" to the website, including statistics about badges awarded, what you think went well,
what you think future chairs should improve, and anything else you'd like to say.
This is your time to voice your opinion!

## Optional: Send feedback forms

You can help improve the general artifact evaluation process by asking evaluators and authors for their feedback.
For instance, was the call for evaluators/artifacts clear? Did they have enough guidance? Did the process go smoothly? How was the workload? Do they have any other comments?

You can use this step to validate any specific improvements you made during the process.

Remember that the more questions you ask, the fewer people will complete the form,
and the sooner you send the feedback form once evaluation decisions are made, the more people will complete the form.
Do not wait a week to send forms.


# Appendix: Email templates

These emails include `ALL_CAPS_PLACEHOLDERS`, and some make references to specifics that may or may not be applicable to your venue such as specific badge names.


## Asking past evaluators if they're interested

```
Dear TITLE_RELATED_TO_CONTEXT,

We are putting together an artifact evaluation committee for VENUE,
and we thought you might be interested since REASON.

If you would like to help make science reproducible and learn more about good artifact practices along the way,
please sign up at LINK before DATE!

If you know anyone else who might be interested, feel free to forward them this email.

Best regards,
The VENUE artifact evaluation chairs (AE_CHAIRS_NAMES)
```


## Notifying accepted evaluators

```
Hi,

We VENUE artifact evaluation chairs are delighted to inform you that your application for the artifact evaluation committee has been accepted!

Please confirm your intent to be an evaluator using this tiny form: FORM_LINK

Once that is done, you will receive an email from the submission system with credentials.
If you do not receive such an email, please contact the artifact evaluation chairs at AE_CHAIRS_EMAIL.

Best regards,
The VENUE artifact evaluation chairs (AE_CHAIRS_NAMES)
```

## Notifying rejected evaluators

```
Hi,

We are sorry to inform you that your application for the VENUE artifact evaluation committee has been rejected.

Unfortunately, as we received more applications than we had spots on the committee, we had to reject some applicants.

This does not mean anything about you as a person, and we encourage you to apply to future artifact evaluations.

Best regards,
The VENUE artifact evaluation chairs (AE_CHAIRS_NAMES)
```


## Reminding authors to submit

```
Dear VENUE author,

Congratulations on your accepted OR_UNDER_REVISION paper!

We would like to invite you to submit the artifact of your paper for optional evaluation.
VENUE strongly believes that the dissemination of research artifacts encourages replication and reproduction,
enables scientists to extend previous work, and increases the impact of your work.
Papers whose artifact has passed the artifact evaluation process are recognized by one or more badges appearing on the paper's first page.
In the unlikely case where your artifact does not receive badges, your paper will not be affected.

To register your artifact, please fill the submission form no later than DATE (TIMEZONE) on SUBMISSION_LINK.
Please read the call for artifacts (CFA_LINK) for more details about the submission and the evaluation process.

If you have any questions or concerns regarding artifact evaluation,
please do not hesitate to contact us at AE_CHAIRS_EMAIL.

Best regards,
The VENUE artifact evaluation chairs (AE_CHAIRS_NAMES)
```


## Asking authors who did not submit for feedback

```
Dear VENUE author,

Congratulations once more on your accepted OR_UNDER_REVISION paper.

We have seen that you have not registered your artifact for evaluation and we would like to understand your decision better.
To that aim, we would really appreciate if you could let us know why you chose not to submit an artifact.
Our primary goal is to understand what, as a committee and as a community,
we could have done differently to better assist you in the process of submitting your artifact for evaluation.

If you simply missed the artifact registration deadline, but you are still interested in applying for artifact evaluation, please let us know.

Best regards,
AE_CHAIRS_NAMES
```


## Notifying evaluators that evaluation has started

```
Dear VENUE artifact evaluator,

Reviews for the submitted artifacts have been assigned to all the members,
so the early "kick the tires" phase of the artifact evaluation process has officially started.

This phase will last until DATE and its purpose is to let you determine whether you have everything you need
for a full review of the artifact assigned to you, e.g., the artifact itself, documentation,
any necessary hardware or other dependencies, and so on.

If you realize that is not the case, please discuss any issues with your fellow evaluators
and inform the authors as soon as possible, so that they have enough time to fix those.

Reviewers of each artifact should agree and post a single comment visible to authors including:
- Whether you have everything you need for the evaluation, and if not, what is missing
- A list of which results you will reproduce for each claim
- In case of shared hardware, a time frame of who will run experiments when

The following guide should be helpful: https://sysartifacts.github.io/evaluator-guide.html

As a reminder, you do **not** have to evaluate the papers themselves, only the artifacts.
The papers have already been accepted by the program committee.

Best regards,
AE_CHAIRS_NAMES
```


## Notifying evaluators that the early evaluation phase is over

```
Dear VENUE artifact evaluator,

It is now time to fully evaluate the artifacts and publish reviews.
Some evaluators have even already published reviews; these can still be edited and improved until the artifact decisions.

You are still able to, and are encouraged to, discuss with the authors if you cannot reproduce claims or if you encounter any issues with the artifacts.
Please do so in a constructive and structured form explaining what you were able to achieve while providing details such as error messages.

Your reviews should explain at least why an artifact deserves which badges, based on the badge checklists: LINK

Also use your own judgment.
If an artifact meets all checklist criteria for a badge, or if there is a good reason for the unmet criteria to not be deal-breakers,
the badge should be awarded. You can also include additional suggestions for the authors to improve their artifacts if you have any. 

You do _not_ need to evaluate the "Artifacts Available" badge, as we will ask authors at the end of the process to make their final version permanently available.

Remember that the Artifacts Functional and Results Reproduced badges require not only running the code but also auditing it to ensure that
(for Artifacts Functional) the code is documented and understandable, and (for Results Reproduced) the code actually does what the paper states it does.
Merely reproducing similar output as the paper, such as performance metrics, is not enough, the artifact must actually do what it claims to do.

You are not expected to understand every single line of code immediately,
but you should be confident that the artifact overall matches the paper's description.

Reviews are due by DATE (TIMEZONE).

Thank you once again for helping make science reproducible!

Best regards,
AE_CHAIRS_NAMES
```

## Asking authors to permanently archive their artifacts

```
Dear NAME,

If you requested the "Available" badge, we ask that you permanently archive the version of your artifact that passes evaluation on a platform such as Zenodo or Figshare.
This is because platforms like GitHub allow the deletion and overwriting of data, making them unsuitable for permanent archival.

**Please post a link to a DOI with the archived version of your artifact in the comments** once your artifact is finalized if you have not already done so.

You may find Zenodo's GitHub integration useful: https://help.zenodo.org/docs/github/archive-software/
Similarly, for Figshare: https://info.figshare.com/user-guide/how-to-connect-figshare-with-your-github-account/

Best regards,
The VENUE artifact evaluation chairs (AE_CHAIRS_NAMES)
```


## Asking evaluators for feedback

```
Dear NAME,

Thank you once again making science more reproducible by evaluating artifacts for VENUE.

We hope that this was an enjoyable and smooth process, we'd like to make it even better next time, and you can help!

Please take 5 minutes to fill our feedback survey: LINK

Thank you for your help!
AE_CHAIRS_NAMES
```


## Asking authors for feedback

```
Dear NAME,

Thank you once again for submitting your VENUE artifact for evaluation and making science more reproducible.

We hope that the process went smoothly for you, we'd like to make it even better next time, and you can help!

Please take 5 minutes to fill our feedback survey: LINK

Thank you for your help!
AE_CHAIRS_NAMES
```
