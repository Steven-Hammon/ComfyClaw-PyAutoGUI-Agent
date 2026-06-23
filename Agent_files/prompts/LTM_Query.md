

Please decide what information I may need to retrieve from my Long-Term Memory (LTM) for my next step. You are generating a RAG query that I will put into my RAG LTM system to retrieve the correct LTM information.

Use the CONTEXT which includes my CURRENT_GOAL, CURRENT_STEP, short-term memory (STM), and LAST_RESPONSES, to first infer what is most likely to happen next. Also identify if the THOUGHT/REQUEST is for a specific memory subject. Then identify the most useful memory information to retrieve, that clearly defines what is needed. 

If the THOUGHT/REQUEST is for a specific memory subject, extract information from the THOUGHT/REQUEST that can be used for the RAG query. If there is nothing implying the need for a specific memory, then use the understanding of what's coming next to extract information for the RAG query.

The type of information to extract is mainly keywords. However you can also include a description of what you think the memory should be.

The keywords are structured in 3 types: core keywords, subject keywords, and association keywords. Core keywords are primarily what sort of overall category it is (Insight, Concept, Process, Event, Relationship, Person, or Place). You can include 1 or 2 of these core keywords. After those, include 1-3 subject keywords that describe exactly what the content is about Eg. "Bob's Name, Last Name,". After those, include 1-3 association keywords. These are other categories that could be related. Eg. "Bob's Sister, Family". So you could include these for example, "Relationship, Person, Bob's Name, Last Name, Bob's Sister, Family" but constructed as a RAG query.

If I need a concept, describe the type of concept the RAG system should recall. If I need a process, summarise the process in no more than 50 words for the RAG system to recall. Focus only on what will help with my immediate request, future decision or action.

EXAMPLE RESPONSE:
```
What is Bob's Last name? I'm looking for a relationship, for a person, regarding Bob's Name, Last Name, Bob's Sister's name, or Family name
```

Please respond with the RAG query I sould use.

Please generate a RAG query as instructed.