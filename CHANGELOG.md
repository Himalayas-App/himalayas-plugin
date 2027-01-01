# Changelog

## 1.0.5

- `apply-to-jobs` covers screening questions: `get_apply_link` may list an
  employer's questions first, and returns the link once the user's own answers
  meet the employer's requirements. The tool reference lists
  `screening_answers`.
- `find-remote-jobs` covers `hide_ai_training` on `search_jobs`, which leaves
  out AI training roles (data annotation, AI tutoring, model evaluation and
  RLHF gig work) for users who say they don't want them. The tool reference
  lists it.
- `find-remote-jobs` covers `languages` on `search_jobs`: ISO 639-1 codes for
  the spoken languages the work is in, such as `["de"]` for German-speaking
  jobs. A job matches when any of them is required, preferred or the language
  the ad is written in. The tool reference lists it.
- `post-remote-jobs` lists two screening question types, yes/no and multiple
  choice, with `correct_option` as the right answer's text. Himalayas no
  longer accepts new free-text questions or checks free-text answers.
- `apply-to-jobs` and `track-applications` cover jobs that take applications
  on Himalayas: `get_apply_link` returns a link to the form there, and the job
  is marked as applied only when the user submits it.
- The tool reference lists `countries` on `create_company_job` and
  `update_company_job`, and `apply_on_himalayas` on `update_company_job`.

## 1.0.4

- Descriptions call Himalayas a remote job board, the words people use for
  it, in every manifest, the README and the `himalayas-basics` skill. No
  skill, command or tool changed.

## 1.0.3

- The repository holds only Markdown, JSON and PNG files, as the Claude
  plugin directory requires. The ChatGPT build scripts moved to the
  himalayas-mcp-private repo (`scripts/plugin/`), and the Cursor logo is the
  PNG. In `chatgpt/` only the README's build steps changed; its manifest and
  skills are unchanged.

## 1.0.2

- Account-free job posting (`post_job_public`) is gone from the connector;
  jobs are posted from the account that owns the company.
- Messages to candidates and companies are draft-then-send: a preview and a
  `confirm_token` first, then a second call sends that exact text once.
- The tool reference says connector talent search has no paid placement, and
  which job tools return a Stripe checkout.

## 1.0.1

- Listing text leads with remote jobs and names both workflows: job search,
  the application tracker, tailored resumes and cover letters, salary data,
  and posting jobs and hiring for employers. Keywords cover the same tasks.

## 1.0.0

- First release: the hosted Himalayas MCP connector, ten commands, and nine
  skills for remote job search, applications, the tracker, the candidate
  profile, company and salary research, job posting, talent sourcing and the
  company profile.
