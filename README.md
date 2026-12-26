# AI model licences compared

"Open" does not mean "no conditions". This repository compares five common licences on the points to settle before using a model.

> Study notes, not legal advice. Texts checked in December 2026. Always read the version shipped with the model.

## Comparison

| | MIT | Apache 2.0 | CreativeML OpenRAIL-M | Llama 4 Community | CC BY-NC 4.0 |
|---|---|---|---|---|---|
| Commercial use | Yes | Yes | Yes | Yes, with conditions | No |
| Modify and redistribute | Yes | Yes | Yes | Yes, with conditions | Yes, non-commercially |
| Express patent licence | No | Yes (s. 3) | Yes (s. 3) | Not itemised | No, expressly excluded (s. 2(b)(2)) |
| Use restrictions | None | None | Yes (Attachment A) | Yes (use policy) | Non-commercial only |
| Terms to pass downstream | Copyright and permission notice | Licence, notices, statement of changes (s. 4) | Use restrictions (s. 4 and 5) | Copy of the agreement | Attribution (s. 3(a)), no added restrictions (s. 2(a)(5)) |
| User threshold | No | No | No | 700 million a month (s. 2) | No |
| OSI-approved open source | Yes | Yes | No | No | No |

## Points to watch

### Llama 4: the clause Europeans should read
The use policy withholds the section 1(a) rights in **multimodal models** from individuals domiciled in the EU and from companies with their principal place of business there. End users of a product that includes those models are not affected.

Other duties:
- display "Built with Llama" (s. 1.b.i);
- start the name of a distributed model with "Llama" if it was trained on Llama **or on its outputs** (s. 1.b.i);
- keep the attribution line in a "Notice" file (s. 1.b.iii).

Governing law: California (s. 7).

### OpenRAIL-M: permissive, with forbidden uses
The structure resembles Apache 2.0, with two differences:
- Attachment A lists forbidden uses, including medical advice and some fully automated decisions;
- those restrictions must appear in every downstream agreement (s. 4). Fine-tuning does not remove them.

The licensor claims no rights in outputs, but the user is accountable for them (s. 6).

### Apache 2.0 or MIT?
Apache 2.0 grants an express patent licence (s. 3). That patent licence ends if you sue anyone claiming that the work infringes a patent. MIT does not mention patents. For business use, that is often the deciding point.

### CC BY-NC 4.0: what "non-commercial" means
The test is whether the use is primarily intended for or directed towards commercial advantage or monetary compensation (s. 1(i)). It looks at the use, not at who the user is. Patent and trade mark rights are not licensed (s. 2(b)(2)).

### Model licence and data rights
A licence covers the weights. It does not guarantee that the training data was used lawfully. These are two separate checks.

## Seven questions before using a model

1. Which licence is it, and which version?
2. Is the model derived from another one? Which licence covers the base?
3. Is my use commercial?
4. Does a limit on use, territory or size apply to me?
5. What must I display, name or attach?
6. Which terms must I impose on my own users?
7. What does the model card say about training data?

## Sources

- [Llama 4 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama4/LICENSE) and [use policy](https://github.com/meta-llama/llama-models/blob/main/models/llama4/USE_POLICY.md)
- [CreativeML Open RAIL-M](https://github.com/CompVis/stable-diffusion/blob/main/LICENSE)
- [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), [MIT](https://opensource.org/license/mit), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/legalcode)

Spotted a mistake? Please open an issue.
