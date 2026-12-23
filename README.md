# Veritas ATS Studio

**A resume scorer that shows its work.** Paste a job description and a resume. Veritas builds a rubric from the job description, scores the resume against it, and points to the resume line behind each piece of evidence.

![Veritas scoring a fictional resume at 92 out of 100, with the points broken out by category](docs/screenshot.png)

## Why I built it

Most resume scores are a number with no explanation. I spend my career asking what evidence supports a claim, so I wanted a tool that answers that question for its own score. If Veritas gives someone 24 out of 25 for impact, you can see which lines earned it.

## How it scores

| Part | Weight | What it looks for |
|---|---|---|
| Hard gates | Pass or hold | Required experience, degrees, certifications and licenses |
| Core competencies | 30% | Skills from the job description, with more credit for proof in a role than a skills list |
| Business impact | 25% | Numbers, outcomes and before-and-after changes |
| Scope and leadership | 25% | Team size, budget, title level and reach, compared with what the role asks for |
| Narrative and signal | 20% | Length, structure, plain wording and strong verbs |

You can edit the rubric. The **Method & lab** tab explains every rule and lets you test how two words match.

## Try it

1. Download `index.html` from this page.
2. Open it in a browser. There's nothing to install.
3. Pick one of the three samples and choose **Evaluate candidate**.

The people and companies in the samples are fictional.

## Privacy

Scoring runs in your browser, and the resume stays on the page. The optional AI review sends the job description and resume to the AI provider you choose, and only when you ask it to. The page loads its fonts from Google.

## What it isn't

This is a working prototype. It hasn't been validated for hiring decisions or tested for bias, so please don't use it to screen real candidates. It works best as a way to see how a rubric turns into a score.

## Built with

One HTML file with plain JavaScript, made with AI coding tools.

By [Dennis Griffin, EdD](https://www.dennisrgriffin.com)
