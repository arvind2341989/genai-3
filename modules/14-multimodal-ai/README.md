# Module 14 — Multimodal Generative AI

## Learning objectives

- distinguish text, image, audio, and video input/output tasks;
- identify preprocessing, size, latency, consent, and accessibility concerns;
- design a modality-aware request contract;
- understand that modality adds new failure and safety classes.

## Pipeline

~~~mermaid
flowchart TD
    I["Text, image, or audio input"] --> P["Validate format, size, consent"]
    P --> M["Multimodal model"]
    M --> O["Text or media output"]
    O --> V["Safety, quality, provenance checks"]
    V --> A["Accessible presentation or review"]
~~~

## Java contract

~~~java
sealed interface ContentPart permits TextPart, ImageReference, AudioReference {}

record TextPart(String text) implements ContentPart {}
record ImageReference(URI uri, String mediaType, String altText)
        implements ContentPart {}
record AudioReference(URI uri, String mediaType, Duration duration)
        implements ContentPart {}

record MultimodalRequest(List<ContentPart> parts, String task) {}
~~~

Passing a URI to a model requires strict origin, access, expiry, and content validation. Arbitrary user-supplied URLs can enable server-side request forgery or data exposure.

## Tasks

| Task | Example | Key risk |
| --- | --- | --- |
| Vision understanding | Extract fields from a form image | OCR error and sensitive data |
| Image generation | Draft a campaign concept | Copyright, identity, harmful content |
| Speech-to-text | Transcribe a meeting | Consent and speaker attribution |
| Text-to-speech | Read an answer aloud | Voice consent and disclosure |
| Audio dialogue | Voice assistant | Real-time latency and interruption |
| Video generation | Concept storyboard | Misleading synthetic media |

## Additional controls

- verify file signatures rather than trusting extensions;
- set byte, pixel, duration, and frame limits;
- scan uploads and isolate processing;
- strip unnecessary metadata;
- obtain and record consent;
- offer captions, transcripts, and alt text;
- check generated-media policy and provenance needs;
- avoid biometric or identity inference without authority;
- apply retention and deletion policies to media.

## Knowledge check

1. Why is a remote media URL a security concern?
2. Which validation applies before sending an image?
3. How can multimodal systems support accessibility?
4. Why does audio transcription require consent analysis?
5. What does provenance mean for generated media?
