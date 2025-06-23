**What is DLM?**

* A lightweight hybrid AI model that utilizes SpaCy, NLTK, SQLite, and Chain-of-Thought (CoT) simulation, enabling it to be trained and deployed across business websites, personal projects, and industry applications. DLM is designed for adaptability and low resource usage, making it ideal for environments where a full-scale LLM is unnecessary or impractical. It supports dynamic learning through structured memory, natural language processing, and mathematical reasoning, allowing it to answer domain-specific queries, perform computations, and evolve.

**Core Features**

* _Learn_: This mode enables you to train the model with domain-specific queries, making it a powerful tool for building intelligent assistants tailored to a particular industry or topic. To get started, provide the name of an empty .db (SQLite) file; no external SQL applications needed. The system will automatically create and manage the database for you. Once trained, the model stores the input queries and their associated responses in a structured format. Later, when a user asks a query that is semantically similar to one previously learned, the bot recalls the most relevant match and responds using flexible, templated responses, ensuring a dynamic and context-aware interaction

* _Recall_: Once the bot has been sufficiently trained with all the necessary domain-specific queries, you can switch it to Recall mode, ideal for commercial use and real-world deployment. In this mode, the bot becomes read-only, meaning you can no longer train it with new queries or make corrections on the fly. This ensures stability, consistency, and reliability in production environments where the bot is expected to respond accurately based on its existing knowledge base. It’s designed for use in customer-facing applications, internal tools, or any project that requires a dependable AI assistant

* _Compute_: If your project involves handling arithmetic operations, geometric calculations, or unit conversions, whether through user queries or by parsing internal documents containing computation tasks, Compute mode is the ideal choice. In this mode, the bot intelligently interprets natural language math problems and performs the required calculations using built-in parsing logic and contextual understanding. It supports a wide range of expressions, from simple numerical operations to more complex unit-based conversions, making it suitable for both interactive user-facing tools and backend automation tasks that require on-the-fly computation

* _Display-Thought_: For added transparency and debugging, the Display-Thought toggle allows you to control whether the bot reveals its internal reasoning process, also known as Chain-of-Thought (CoT), every time the ask() method is invoked. When enabled, the bot will display a step-by-step breakdown of how it interprets the query, including parsing logic, named entity recognition, computation steps, and, in SQL mode, how it searches, matches, and retrieves relevant entries from the knowledge base. When disabled, it functions as a black box, providing only the final response without exposing the underlying reasoning. This feature is useful during development, testing, and educational demonstrations.

**Key Advantages**

* The DLM bot stands out by offering a powerful blend of natural language understanding, lightweight design, and transparent reasoning, all without requiring an internet connection. Unlike traditional black-box AI models, DLM uses a clear Chain-of-Thought (CoT) process to show how it interprets and responds to user queries, whether it's recalling domain-specific knowledge from a local SQL database or solving arithmetic and unit conversion problems on the fly. Its ability to learn from custom queries, adapt to any industry, and operate entirely offline makes it ideal for privacy-conscious applications, embedded systems, and environments with limited connectivity. DLM is designed to be efficient, explainable, and easily deployable, making it a practical AI assistant for personal, business, or educational use cases.

**Basic Usage Example**

```python
from dlm import DLM

computation_model = DLM("compute", "general_base.db") # mathematical queries
memory_model = DLM("recall", "general_base.db") # trained non-computational queries

print("This is a DLM Demo. This bot has both a 'computation model' and a 'memory model' built-in.")
user_choice = input("To run the 'computation model', type \"c\" or type \"m\" for the 'memory model': ")

while user_choice.lower() != "c" and user_choice.lower() != "m":
    user_choice = input("Please type either \"c\" or \"m\": ")

print("\n")

display_thought = input("Type \"True\" to see the bot's Chain-of-Thought (CoT) or type \"False\" to have it be a Black-Box (BB): ")
while display_thought.lower() != "true" and display_thought.lower() != "false":
    display_thought = input("You must type either \"True\" or \"False\": ")

display_thought = bool(display_thought.title())

print("\n")

while user_choice.lower() != "stop":
    if user_choice == "c":
        user_choice = input("Q (computation): ")
        computation_model.ask(user_choice, display_thought)
    else:
        user_choice = input("Q (memory): ")
        memory_model.ask(user_choice, display_thought)
    print("\n")
    user_choice = input("Do you want to continue. Type \"stop\" to end the demo, or else enter \"c\" or \"m\" like before: ")
    while user_choice.lower() != "c" and user_choice.lower() != "m" and user_choice.lower() != "stop":
        user_choice = input("Please either type \"stop\", \"c\" or \"m\": ")
    print("\n")
```