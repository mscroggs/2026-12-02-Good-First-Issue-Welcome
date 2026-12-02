---
marp: true
theme: default
---

![bg fit](assets/ucl-banner.png)

<br/><br/><br/><!-- aesthetic vspace so the title isn't too close to the UCL banner -->

# ARC-CCMI Winter Open-source good-first-issue hackathon

### [@mscroggs](https://github.com/mscroggs) [@dpshelio](https://github.com/dpshelio/) (Based on material written by [@samcunliffe](https://github.com/samcunliffe))

2026-12-02

---

# Open source

- What do we mean by 'open source'?

---

# Open source

<!-- prettier-ignore-start -->

- [Open source initiative defines 10 things that make a project open source](https://opensource.org/osd).
- If you're writing research code for funded research you may _have_ to open it.
- If you're working on a project with an industrial partner: check first.
- As students you normally retain intellectual property of your work
  (policies: [UCL](https://www.ucl.ac.uk/enterprise/staff/policies-supported-innovation-enterprise/ucl-intellectual-property-ip-policy#3), [Imperial](https://www.imperial.ac.uk/enterprise/students/intellec>
* We tend to work "open by default".
  - More secure?
  - Easier to debug.
  - Easier to collaborate.
  - Easier to cite and get credit.
  
<!-- prettier-ignore-end -->

---

# Sam and Matt's tips for choosing a license

## [Browse choosealicense.com](https://choosealicense.com/)

- Think about this at the start of a project.
- Use an OSI approved license (don't write your own).
- Go as permissive as you can.
- Be aware of GPL code and linking against GPL libraries.
- Follow your community’s normal license if you don’t have some reason to do something else.

---

# The main ones

<center>

|              |                |
| ------------ | -------------- |
| [MIT]        | [BSD 3-Clause] |
| [Apache 2.0] | [GPLv3]        |

</center>

[MIT]: https://choosealicense.com/licenses/mit/
[BSD 3-Clause]: https://choosealicense.com/licenses/bsd-3-clause
[Apache 2.0]: https://choosealicense.com/licenses/apache-2.0/
[GPLv3]: https://choosealicense.com/licenses/gpl-3.0/

---

# Public code but no license?

## [Here's what choosealicense.com says](https://choosealicense.com/no-permission/)

---

# Thank you for coming!

The goal of this hackathon is to help new people make their first open-source contribution.
This could be:

- Fixing a bug. Adding a test.
- Improving documentation.
- Fixing broken links on a website.
- ...

A second goal is to work with someone you haven't worked with before!

## Plan of action

Break up into small groups or pairs. Find something. Work on it.

---

# Rough outline of the "how"...

Find a project and an issue you think you can fix. Looking for the ![h:1em](assets/good-first-issue-label.png) can help. Then read their contributor guidelines.

If a project doesn't have contributor guidelines, a typical workflow is:

0. Read contributor guidelines
1. [Fork] the project's repository, clone (`git clone`) your fork onto your laptop.
2. Fix the issue.
3. Commit (`git commit`) your fix, push to your fork (`git push`).
4. Open a [pull request].

Shout if you need help! There are at least 2 helpers around!

[Fork]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo
[pull request]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests

---

# If you don't know what to work on

- Is there any software you actively use that you could contribute to?
- Browse [ForGoodFirstIssue](https://forgoodfirstissue.github.com).
- We have some ideas: [ccmi-cdt.github.io/software-engineering-fundamentals/open-source.html](https://ccmi-cdt.github.io/software-engineering-fundamentals/open-source.html)

---

# End

If you're comfortable, please add a comment to [this issue](https://github.com/UCL-ARC/good-first-issue-hackathons/issues/12) with the URL(s) to any pull requests or issues you've created in this workshop!

Thanks for coming!
