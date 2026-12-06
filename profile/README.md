<img width="100%" alt="Koel Labs" src="https://github.com/user-attachments/assets/0e7cf381-3c44-402e-a58d-4af419037a1e" />

[![Website](https://img.shields.io/badge/Website-Koel%20Labs-222222?style=for-the-badge&logo=googlechrome&logoColor=white)](https://koellabs.com)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/KoelLabs)
[![Mozilla Builders](https://img.shields.io/badge/Mozilla%20Builders-000000?style=for-the-badge&logo=mozilla&logoColor=white)](https://builders.mozilla.org/project/koel-labs/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/koel-labs/)

# Koel Labs

**Building better speech technology for everyone.**

We are an independent speech research lab and technology company building state-of-the-art models, datasets, benchmarks, and applications that make speech technology more accurate, accessible, and equitable.

Much of today's speech technology is built and evaluated on a narrow subset of the world's voices. We believe speech technology should work for people across accents, dialects, linguistic backgrounds, and speech impairments.

We bridge the gap between research and real-world applications: developing open research infrastructure and bringing our advances directly to users through products like [Slay Speech](https://slayspeech.com).

## Slay Speech

[Slay Speech](https://slayspeech.com) is our English-speaking practice app, available on iOS and Android and downloaded tens of thousands of times.

Built on our phonetic transcription and pronunciation assessment technology, Slay Speech helps learners build confidence speaking English through:

- Interactive lessons built around short video stories and everyday situations.
- Word-level pronunciation scoring and targeted phoneme-level feedback.
- Personalized practice for challenging words and sounds.
- Real-world conversations, including interactive voice calls.
- Captions, explanations, and feedback in over 100 languages.

Our technology goes beyond conventional speech recognition by analyzing how words are pronounced, rather than just identifying what was said. This allows us to give learners actionable feedback on specific sounds without requiring any knowledge of phonetics.

[Explore Slay Speech](https://slayspeech.com) · [App Store](https://apps.apple.com/us/app/slay-speech-english-speaking/id6766172003) · [Google Play](https://play.google.com/store/apps/details?id=com.slayspeech.app)

## Speech Research

Our research focuses on robust phonetic transcription, pronunciation assessment, speech recognition across diverse speaker populations, and the datasets and evaluation methods needed to advance these fields.

### Models and Benchmarks

Our flagship model, [XLSR-English-01](https://huggingface.co/KoelLabs/xlsr-english-01), transcribes English speech into the International Phonetic Alphabet (IPA), capturing the sounds people actually produce.

Designed to generalize across native, non-native, and atypical speech, our models enable fine-grained linguistic analysis and practical applications in pronunciation learning and speech accessibility.

Our Interspeech 2026 research introduces a curated 80-hour benchmark spanning native, non-native, and post-stroke speech, and achieves a 2.3× reduction in weighted phone feature error rate over prior systems.

We make our research code, model weights, standardized datasets, and evaluation infrastructure available to the research community.

- [Models and datasets on Hugging Face](https://huggingface.co/KoelLabs)
- [English IPA transcription leaderboard](https://huggingface.co/spaces/KoelLabs/IPA-Transcription-EN)
- [Training, evaluation, and data processing code](https://github.com/KoelLabs/ML)

### Publications

**Connecting the Dots: Enduring Performance Gaps in ASR Systems Between Standard and Minority English Varieties**  
*IEEE Spoken Language Technology Workshop (SLT), 2026*

A longitudinal evaluation of 16 speech recognition systems across eight datasets, demonstrating that advances in ASR do not reliably close performance gaps between mainstream and minority English varieties.

[Paper](https://arxiv.org/abs/2610.17761) · [Code and data](https://github.com/smfsamir/longitudinal-asr-eval)

**Scaling Human and G2P Supervision for Robust Phonetic Transcription**  
*Interspeech 2026*

An investigation into how phonetic transcription scales with expert human annotation and grapheme-to-phoneme supervision, highlighting the importance of diverse human labels and ASR pretraining for robust generalization.

[Paper](https://www.isca-archive.org/interspeech_2026/metzger26_interspeech.html) · [Code](https://github.com/KoelLabs/ML) · [Model](https://huggingface.co/KoelLabs/xlsr-english-01)

Find more of our work on our [research page](https://koellabs.com/research) and [blog](https://koellabs.com/blog).

## Public Repositories & Resources

| Repository / Resource | Description |
| --- | --- |
| [ML](https://github.com/KoelLabs/ML) | Speech model training, fine-tuning, dataset processing, evaluation, and research experiments. |
| [server](https://github.com/KoelLabs/server) | Python-based speech model inference and pronunciation feedback infrastructure. |
| [koellabs.com](https://github.com/KoelLabs/koellabs.com) | Our public research and company website. |
| [Hugging Face](https://huggingface.co/KoelLabs) | Pretrained models, processed speech datasets, and interactive research tools. |
| [IPA Transcription Leaderboard](https://huggingface.co/spaces/KoelLabs/IPA-Transcription-EN) | Comparative evaluation of English phonetic transcription systems. |

## Our Team

Koel Labs was founded in 2024 by three students who, as immigrants and children of immigrants, experienced firsthand how language barriers can affect confidence, communication, and opportunity.

Today, we continue to build at the intersection of speech science, machine learning, engineering, and product design.

- [Alexander Metzger](https://sandergi.com/) — Co-Founder & CEO
- [Aruna Srivastava](https://www.linkedin.com/in/arunasr) — Co-Founder & CTO
- [Ruslan Mukhamedvaleev](https://www.ruslan.in) — Co-Founder & CPO

We were part of the inaugural [Mozilla Builders Accelerator](https://builders.mozilla.org/cohort/accelerator_2024/) in 2024, which supported our early work on open and inclusive speech technologies.

## Our Commitment to Equitable Speech Technology

There is no single correct way to speak a language.

We believe speech systems should accommodate the diversity of human speech rather than force speakers to conform to a single standard. Our work emphasizes representative datasets, transparent evaluation, and robust performance across speaker populations.

In language learning, our goal is to empower people to communicate confidently and achieve their personal speaking goals, not to erase their identities or accents.

## Open Research & Licensing

We believe that advancing speech technology requires collaborative and reproducible research.

Our public research and engineering resources are released under their respective licenses:

- **Machine learning and inference code:** GNU AGPL-3.0.
- **Model weights and datasets:** Generally AGPL-3.0, with select releases under MPL-2.0 and applicable dataset-specific terms.
- **Company website:** FSL-1.1-Apache-2.0.

Please refer to the individual repository, model card, or dataset card for its applicable license.

We retain all rights to the Koel Labs and Slay Speech brands, logos, and original website content.

## Collaborate With Us

We welcome contributions from researchers, linguists, engineers, clinicians, educators, and anyone interested in making speech technology better.

- Contribute to our public repositories through issues and pull requests.
- Explore our models, benchmarks, and datasets on [Hugging Face](https://huggingface.co/KoelLabs).
- Read our [contributing guidelines](https://github.com/KoelLabs/.github/blob/main/CONTRIBUTING.md).
- Reach out to discuss research collaborations and applications of our technology.

**Contact:** [info@koellabs.com](mailto:info@koellabs.com)

[Koel Labs](https://koellabs.com) · [Slay Speech](https://slayspeech.com) · [Hugging Face](https://huggingface.co/KoelLabs) · [LinkedIn](https://www.linkedin.com/company/koel-labs/)

---

*Researching, building, and shipping with ❤️ from the San Francisco Bay Area.*
