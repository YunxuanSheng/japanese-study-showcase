# Japanese Study

**Japanese learning and JLPT preparation · Product case study**

[Open the learning service](https://www.admitigo.com/study) · [About the builder](https://github.com/YunxuanSheng)

## Screenshots and walkthrough

[**View the guided visual demo →**](DEMO.md) · [Engineering design note](ENGINEERING.md)

![Product interface](assets/study-navigation.jpg)

*Captured December 11, 2026. See the walkthrough for scope and context.*

## At a glance

| Area | Product focus |
| --- | --- |
| Vocabulary and grammar | Study and review views |
| Reading | Japanese/Chinese companion views |
| Mock practice | Timed paper navigation and review |
| Progress | Separate personal learning records |

## Why I built it

I am studying Japanese and have earned the JLPT N4 certificate. Japanese Study connects that personal learning goal with product development: bringing practice, review, and reading into one learning experience.

## My role

I build and maintain the learning application, including its browser interface, Python service, study flows, and release process. I use AI coding tools and review and validate the changes I ship.

## Learning experience

- Vocabulary and grammar study views.
- Reading practice with Japanese and Chinese companion views.
- Mock-paper flows with navigation, timing, submission, and review.
- Learning history and review of previous mistakes.

These areas are represented in the private application. Content availability and answer-key verification vary by catalog; the presence of a mock-paper interface does not guarantee that every paper has verified scoring.

## Engineering overview

```mermaid
flowchart LR
    A[Learner browser] --> B[Study account gateway]
    B --> C[Python learning service]
    C --> D[External study catalog]
    C --> E[Separate learner records]
    C --> F[Browser study views]
```

The learning service uses Python and a browser UI, with an externally managed SQLite catalog. The account gateway currently lives in the Admitigo application. The Study source has its own private repository; complete account-service independence remains further work.

## Decisions and tradeoffs

- **Separate content and progress:** question catalogs and personal learning records have different storage and release needs.
- **Preserve learning history:** application releases must not overwrite learner records.
- **Readable study interactions:** vocabulary, grammar, reading, and mock modes need consistent controls and clear answer states.
- **Explicit scoring limits:** unverified answer keys should not be presented as reliable scoring.

## Quality approach

The private repository contains isolated tests for learning flows, profile separation, and packaging boundaries. Tests use synthetic fixtures; they do not establish the accuracy of third-party exam answers. This documentation update did not rerun the application test suite or perform a new production acceptance test.

## Public demonstration and privacy

The live entry currently leads to Study authentication. This repository is a documentation-only showcase. Application source, learner records, question text, scans, audio, credentials, and deployment configuration are not published here. Third-party learning material is not offered under a source-code license.

The visual walkthrough shows the live practice entry and navigation. A separate answering demonstration with synthetic content remains future work.

## Contact

[Yunxuan Sheng on LinkedIn](https://www.linkedin.com/in/yunxuan-sheng-1aa119241) · [Email](mailto:yunxuansheng@outlook.com)

---

_Last reviewed: 2026-12-14._
