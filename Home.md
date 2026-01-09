                                                                       # ** DAY 1**

**What is Human Intelligence ?**

Human intelligence is the natural ability of humans to think, understand, learn, reason, and solve problems. It involves creativity, decision-making, emotional understanding, and the capacity to adapt to new situations. It is influenced by biological brain function, experiences, environment, and culture. Human intelligence is flexible, conscious, and multi-dimensional, enabling communication, social interaction, and innovation in the real world.




**What is Neural Network ?**

At the beginning, the neural network knows nothing.
When we give it data, the first thing it does is accept inputs — these inputs can be numbers like age, salary, study hours, or even pixels of an image.
Each input is not treated equally.
The network assigns an importance value, called a weight, to every input. Important inputs get higher weights, less important ones get lower weights.
Next, inside the network, all these inputs and their weights are combined and processed.
This processing happens in the hidden layers, where the network tries to understand patterns in the data.
After processing, the network reaches a decision point.
Here, an activation function decides whether the signal should be strong or weak — just like a human deciding “Yes, this looks correct” or “No, this doesn’t.”
Finally, the network produces an output, which can be a prediction, a classification, or a probability.
If the output is wrong, the network does not stop.
It compares its answer with the correct one, calculates the error, and sends that error backward through the network. During this step, it adjusts the weights so that it performs better next time.
This process repeats again and again with more data, and over time, the neural network learns from its mistakes and becomes more accurate.
That is how a neural network works — by learning patterns through repeated experience and correction.




**What is Deep Learning ?**

It starts with the same foundation as a normal neural network, but instead of having just one or two hidden layers, deep learning uses dozens or even hundreds of hidden layers. That depth allows the model to learn multiple levels of abstraction.
In traditional machine learning, we usually had to manually engineer features. For example, for an image we had to extract edges, textures, and shapes before feeding them to a model. Deep learning removes that manual process by letting the neural network learn these features automatically during training.
The way it works is like a hierarchy. The data first enters the network through the input layer. As it passes through each hidden layer, the representation of the data becomes more meaningful.
For example, if we are training on image data:
The first layers learn very basic features like edges and lines.
The middle layers begin to identify meaningful parts, like ears or eyes.
The deepest layers understand full objects and concepts, such as “this looks like a cat.”
Once the network has produced an output, it compares its prediction with the correct answer and calculates an error. This error is then pushed backward through the network in a process called backpropagation, allowing the model to adjust its internal weights so that the next prediction is more accurate.
This cycle of prediction → error calculation → weight adjustment is repeated over many examples. With time, the network becomes highly accurate without needing explicit human-designed rules or features.
What makes deep learning particularly powerful is that it can learn directly from raw, unstructured data like images, audio, and text, and it continues to improve as more data and computational power are provided.So in simple terms, deep learning is the extension of neural networks to many layers, enabling the system to automatically extract and learn complex patterns from data through repeated experience and correction



                                                                        # ** DAY 2**


**What is a Token ?**

In language models, a token is the smallest unit of text that the model can read, understand, and process. Instead of processing full sentences or even full words, models break text down into tokens, which may represent a complete word, a part of a word, a punctuation mark, or even whitespace. Once text is broken into tokens, each token is converted into a numerical ID so that the model can perform computations on it.

For example, the sentence “Apple is green.” may be split into the following tokens: “Apple”, “is”, “green”, and “.”. This results in four tokens. These tokens are then mapped to numerical IDs such as [5271, 181, 4490, 13]. The model works internally only with these numbers, not the text itself. During text generation, the model predicts one token at a time based on the previous tokens. For instance, after receiving “Apple is”, the model may predict the next token as “green” with the highest probability.

Tokenization is important because it affects how the model learns, how fast it processes input, how much it costs to run, and how long the context of a conversation can be. Modern AI models charge based on token usage and have maximum context windows measured in tokens (e.g., 128,000 tokens), which determines how much information they can remember at once. Tokens offer a balance between flexibility and efficiency, making it possible for models to handle many languages and word variations without requiring separate vocabularies for every possible word form.



**What is Tranformer ?**

A Transformer is a type of deep learning model used in artificial intelligence to understand and generate language. It looks at all the words in a sentence at the same time and learns how they are related to each other. This makes transformers faster and better at understanding meaning compared to older models that read words one by one.

The main idea behind a transformer is called self-attention. Self-attention helps the model figure out which words in a sentence are important to each other. For example, in the sentence “The dog chased the cat because it was scared,” the transformer can understand that the word “it” refers to the cat, because of the context of the sentence. This ability to understand relationships makes transformers very powerful.

Before processing text, transformers break sentences into tokens (small pieces of text) and turn them into numbers. Once processed, the model can either understand the sentence or generate new sentences.

For example, in a translation task, if you give the transformer the English sentence “Good morning”, it can translate it to French as “Bonjour”. It learns translations by studying many sentence examples during training.

Transformers are used in many modern AI systems such as ChatGPT, BERT, GPT-4, and Google Gemini because they are effective at handling language, answering questions, generating text, and even working with audio and images.


**How Different LLMs and Tokenization Work ?**

**How LLMs and Tokenization Work**

LLMs (Large Language Models) do not read full sentences directly the way humans do. Instead, they break the text into smaller units called tokens. A token can be a whole word or part of a word depending on the tokenizer used by the model.

1. **LLMs Process Text Using Tokens**

LLMs convert text into tokens first before processing.

Example:
Text: “Artificial intelligence is powerful.”

Tokenized as: Artificial, intelligence, is, power, ful, .

This allows the model to work at a finer level of meaning rather than whole sentences.

2.** Different LLMs Use Different Tokenization Methods**

Different LLMs use different tokenization strategies based on language and efficiency.

A. GPT Models (OpenAI) – BPE (Byte Pair Encoding)
Breaks words into common subword pieces.
Example: “Internationalization” → Intern, ation, al, ization

B. Google Gemini / T5 – SentencePiece
Works well for multilingual inputs.
Example: “Artificial Intelligence” → ▁Artificial, ▁Intel, ligence

C. Meta LLaMA – BPE Multilingual Variant
Example: “Computational” → Compute, ation, al

D. Anthropic Claude – BPE Variant
Optimized for longer documents such as legal and technical content.

E. Chinese/Japanese/Korean Models – Character Tokenization
Example (Chinese): “我爱你” (I love you) → 我, 爱, 你

3. **Tokens Are Converted Into Numbers**

LLMs do not understand text. They only understand numbers.
After tokenization, each token is mapped to a numerical token ID.

Example mapping:

Artificial → 10345
Intelligence → 875
is → 21
powerful → 500
. → 3

4. **Transformer Layers Process Tokens Together**

Modern LLMs use the Transformer architecture which relies on self-attention to understand relationships between tokens.

Example:
Sentence: “The cat chased the mouse because it was hungry.”

Self-attention helps the model understand that “it” refers to “cat” and not “mouse.”

5. **LLMs Generate Output Token-by-Token**

LLMs do not produce sentences at once. They predict one token at a time.

Example:
Input: “The sky is”
Output tokens: blue, .
Final output: “The sky is blue.”

6. **Different LLMs Have Different Token Limits (Context Windows)**

Different models support different maximum token limits:

GPT-3.5 – ~4,096
GPT-4 – 8K–32K
GPT-4 Turbo / GPT-4o – 128K
GPT-4.1 – up to ~1M
Claude 3 – ~200K
Gemini 1.5 Pro – up to ~1M
LLaMA 2 – 4K–32K

Example:
A 200-page PDF ≈ 100,000 tokens,
so models like Gemini 1.5 Pro or GPT-4.1 can handle an entire book at once.

7. **Tokens Impact Performance and Cost**

More tokens require more computation and therefore more cost.

More tokens = more memory, more compute, and more billing.
Most AI providers bill per token, not per word or per sentence.

**Summary**

Tokenization is how LLMs break language into smaller units, convert them into numbers, process them using transformers, and generate output token-by-token. Different LLMs use different tokenizers and support different token limits, which affects performance, cost, and capability.
