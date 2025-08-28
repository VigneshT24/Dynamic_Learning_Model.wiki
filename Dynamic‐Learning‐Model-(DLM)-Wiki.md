**What is DLM?**

* A lightweight hybrid AI model that utilizes SpaCy, NLTK, HuggingFace Transformer, SQLite, and Chain-of-Thought (CoT) simulation, enabling it to be trained and deployed across business websites, personal projects, and industry applications. DLM is designed for adaptability and comparitively low resource usage, making it ideal for environments where a full-scale LLM is unnecessary or impractical. It supports dynamic learning through structured memory, natural language processing, and mathematical reasoning, allowing it to answer domain-specific queries, perform computations, and evolve.

**Core Features**

* _Learn_: This mode enables you to train the model with domain-specific queries, making it a powerful tool for building intelligent assistants tailored to a particular industry or topic. To get started, provide the name of an empty .db (SQLite) file; no external SQL applications needed. The system will automatically create and manage the database for you. Once trained, the model stores the input queries and their associated responses in a structured format. Later, when a user asks a query that is semantically similar to one previously learned, the bot recalls the most relevant match and responds using flexible, templated responses, ensuring a dynamic and context-aware interaction

* _Apply_: Once the bot has been trained and refined to a usable level, you can switch it to Apply mode, designed for testing and practical experimentation. In this mode, the bot leverages auto-routing to decide whether a query should be handled by its computation engine or memory model, ensuring more accurate and context-aware responses. When the model fails to respond in memory mode, it will then try putting the query to its computation model, making sure it clears any room for misinterpretation.

* _Display-Thought_: For added transparency and debugging, the Display-Thought toggle allows you to control whether the bot reveals its internal reasoning process, also known as Chain-of-Thought (CoT), every time the ask() method is invoked. When enabled, the bot will display a step-by-step breakdown of how it interprets the query, including parsing logic, named entity recognition, computation steps, and, in SQL mode, how it searches, matches, and retrieves relevant entries from the knowledge base. When disabled, it functions as a black box, providing only the final response without exposing the underlying reasoning. This feature is useful during development, testing, and educational demonstrations.

**Key Advantages**

* The DLM bot stands out by offering a powerful blend of natural language understanding, lightweight design, and transparent reasoning, all without requiring an internet connection. Unlike traditional black-box AI models, DLM uses a clear Chain-of-Thought (CoT) process to show how it interprets and responds to user queries, whether it's recalling domain-specific knowledge from a local SQL database or solving arithmetic and unit conversion problems on the fly. Its ability to learn from custom queries, adapt to any industry, and operate entirely offline makes it ideal for privacy-conscious applications, embedded systems, and environments with limited connectivity. DLM is designed to be efficient, explainable, and easily deployable, making it a practical AI assistant for personal, business, or educational use cases.

**Basic Usage Example**

```python
from dlm import DLM

untrained_model = DLM("learn", "general_base.db") # still learning
trained_model = DLM("apply", "general_base.db") # learned and ready to tackle queries

print("This is a DLM Demo. This bot has both a 'computation model' and a 'memory model' built-in, and it will use 'auto-routing' to switch between models")
user_choice = input("To run the 'untrained model', type \"u\" or type \"t\" for the 'trained model': ")

while user_choice.lower() != "u" and user_choice.lower() != "t":
    user_choice = input("Please type either \"u\" or \"t\": ")

print("\n")

display_thought = input("Type \"True\" to see the bot's Chain-of-Thought (CoT) or type \"False\" to have it be a Black-Box (BB): ")
while display_thought.lower() != "true" and display_thought.lower() != "false":
    display_thought = input("You must type either \"True\" or \"False\": ")

display_thought = bool(display_thought.title())

print("\n")

while user_choice.lower() != "stop":
    if user_choice == "u":
        user_choice = input("Q (training): ")
        untrained_model.ask(user_choice, display_thought)
    else:
        user_choice = input("Q (auto): ")
        trained_model.ask(user_choice, display_thought)
    print("\n")
    user_choice = input("Do you want to continue. Type \"stop\" to end the demo, or else enter \"u\" or \"t\" like before: ")
    while user_choice.lower() != "u" and user_choice.lower() != "t" and user_choice.lower() != "stop":
        user_choice = input("Please either type \"stop\", \"u\" or \"t\": ")
    print("\n")
```