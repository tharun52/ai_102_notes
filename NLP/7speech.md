Azure Speech provides APIs that you can use to build speech-enabled applications. This includes:

- **Speech to text**: enables _speech recognition_ in which your application can accept spoken input.
- **Text to speech**: enables _speech synthesis_ in which your application can provide spoken output.
- **Speech Translation**:  can use to translate spoken input into multiple languages.
- **Keyword Recognition**: recognize keywords or short phrases.
- **Intent Recognition**:  uses conversational language understanding to determine the semantic meaning of spoken input.

# Speech to Text API

- **Real-time transcription**: Instant transcription with intermediate results for live audio inputs.
- **Fast transcription**: Fastest synchronous output for situations with predictable latency.
- **Batch transcription**: Efficient processing for large volumes of prerecorded audio.
- **Custom speech**: Models with enhanced accuracy for specific domains and conditions.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/create-speech-enabled-apps/media/speech-to-text.png)

## Azure Speech SDK

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/create-speech-enabled-apps/media/text-to-speech.png)

### Audio formats
- Audio file type
- Sample-rate
- Bit-depth


# Translation of speech:

	Translation of speech builds on speech recognition by recognizing and transcribing spoken input in a specified language, and returning translations of the transcription in one or more other languages.

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/translate-speech-speech-service/media/translate-speech-small.png)


The **TranslationRecognizer** returns translated transcriptions of spoken input - essentially translating audible speech to text.

When you want to perform 1:1 translation (translating from one source language into a single target language), you can use event-based synthesis to capture the translation as an audio stream.

Manual synthesis is an alternative approach to event-based synthesis that doesn't require you to implement an event handler.


# Multimodal model

To handle prompts that include audio, you need to deploy a _multimodal_ generative AI model

Multimodal models available:
- Microsoft **Phi-4-multimodal-instruct**
- OpenAI **gpt-4o**
- OpenAI **gpt-4o-mini**


# Azure Voice Live API

The Voice live API enables developers to create voice-enabled applications with real-time, bidirectional communication. This unit explores its architecture, configuration, and implementation.


