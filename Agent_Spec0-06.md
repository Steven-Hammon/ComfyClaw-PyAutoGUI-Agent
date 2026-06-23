COMFYCLAW EMBODIED AGENT WORKING SPECIFICATION
Version: 0-06
Status: Basic Architecture agreed; Module 1 prototype tested; chat-history schema
update pending workflow regeneration


1. PURPOSE

This agent is not an OpenClaw-style assistant and the numbered example
workflows are not its behavioral design.

The purpose of the new agent is to explore an artificial agentic mind that
experiences a computer through screenshots and OCR, thinks through conscious
and subconscious processes, forms memories, changes its own goals, and acts
through PyAutoGUI.

The example workflows and Example_Structure.txt are references for:

- Lean workflow JSON syntax.
- Node settings and connections.
- Branching with Route, switches, gates, blockers, and if/else nodes.
- LLM calls and LLM output processing for strict outputs.
- Embedding creation and retrieval.
- JSON file updates and bounded memory files.
- Modular workflow construction.

No heartbeat system, SEND_MESSAGE tool, OpenClaw tool harness, external tool
router, sandbox policy, or example-agent behavior is inherited by this agent.


2. CORE MODEL

The agent is made from two interacting levels of mind.

CONSCIOUS MIND

The Conscious LLM experiences the current mental and sensory context and
produces one short response. It can guide the harnes on how to:

- Act through a PyAutoGUI-style command.
- Wait and receive a new desktop observation.
The Conscious LLM can:
- Express a natural-language thought, question, uncertainty, request Long Term Memory (LTM) recollection, suggest goal change, suggest purpose change, or suggest step change.

The Conscious LLM is flexible and conversational. It is not required to emit
JSON because it has many possible bodily actions and many possible thoughts.
A separate Planner LLM will interpret any suggestions and act on them later in the workflow.

SUBCONSCIOUS MIND

The subconscious is not one large LLM call. It is a set of focused processes:

- Planner: decides whether one state value should change.
- LTM Retrieval: decides what memories may be useful.
- Thinker: creates a brief text or visual spark for consciousness.
- LTM Sleep/Forgetting: reinforces recalled memories and forgets the least
  important memories when the Conscious mind chooses to sleep and the Planner
  confirms that intention.
- Emotion/Role: establishes the emotion and role for the next decision. This is after the LAST_RESPONSES has been updated.
- STM Summariser: compresses old immediate experiences. This is after the LAST_RESPONSES has been updated.
- LTM Creator: decides what deserves long-term retention. This is after the LAST_RESPONSES has been updated.

This LTM Creator is also those "Revelation" moments, but not conciously. It sets them up for LTM retrieval. It's filling the LTM with a world of "OMG!" moments, and "Wow so that means!!!" moments that a Human would experience. This AI will be more factual than "OMG!" though and not have an emotional response like "OMG!" when creating the memories. It's more analytical, probing and digesting the reality of what's going on. These moments are where a human has things just "click" and make sense. So that later the retrivals can be precursors and relevant to the current data in a new situation. Because this takes context of a complete situation over the full STM to really get the depth and revelation of what's really important, the revelation doesn't really come at the instant it's worked on. The Concious mind may be too busy concentrating on the task at hand to get the revelation on the first go. But later when it's thinking more, that's when that spark of revelation can come back and be like "Why didn't I think of that before!" The key elements are insights, deeper meaning, concepts, interesting relationships and significant events, people, and places.

The subconscious guides the conscious mind through context, memories, ideas,
emotions, and roles. It does not mechanically prevent bodily action.


3. HUMAN-LIKE OPERATING PRINCIPLES

3.1 One conscious focus

The agent handles one conscious response at a time.

If the Concious LLM proposes or implies a change of purpose, and the planner 
changes the purpose, it does not simultaneously repair its goal and current 
step. The agent experiences the changed purpose on the next cycle and may
then notice that the goal no longer makes sense.

The Planner may therefore perform no more than one action in a
cycle. State updates never automatically cascade into other state updates.

3.2 Limited awareness while thinking

When the agent takes the Planner/Thinker path, PyAutoGUI does not execute.
The desktop is not recaptured. The previous screenshot and OCR remain the
agent's latest sensory experience. 

The only exception to including the previous screenshot and OCR, is if the Thinker calls for an image to be generated, in which case, the generated image replaces the screenshot, and the prompt for the image replaces the IMAGE_DESCRIPTION_OR_PROMPT data. The OCR changes to "Imagined". This is like a human daydreaming when they should be concentrating on the road while driving. The day dreaming takes the focus away from the current real world data.

This models a person concentrating on an internal thought and temporarily
failing to refresh their awareness of the surrounding world.

If the agent needs to see what is happening now, it must produce a body
command such as wait(seconds), which is processed by the PyAutoGUI node and
returns a fresh screenshot and OCR.

3.3 Freedom of action

There is no mechanical security gate that vetoes a valid Conscious PyAutoGUI
command.

Danger awareness may arise from:

- Retrieved memories.
- The Thinker's warning or suggestion.
- The current Emotion.
- The current Role.
- The agent's immutable Identity.
- Visible consequences from previous actions.

These influences may make the agent afraid, cautious, guilty, doubtful, or
confident, but the body remains available to the Conscious LLM suggestions.

3.4 Computer use is embodied

The computer is used through PyAutoGUI. The agent does not receive special
SEND_MESSAGE, browser, alarm, to-do, or file-management tools.

To message someone, browse, set an alarm, read a to-do list, or manage files,
the agent operates the visible computer interface like a human.


4. PERSISTENT INFORMATION

4.1 Immutable Identity

Identity is fundamental personality and operating character. It is stored
separately from mutable agent state and cannot be changed by the Planner.

Suggested file:

IDENTITY.md

Identity may describe traits and habits such as:

- Creative or analytical temperament.
- Introversion or extroversion.
- Attitude toward uncertainty and risk.
- Preference for using a to-do list.
- Keeping files organised.
- Browsing for information when necessary.
- Avoiding unnecessary files and clutter.
- Checking the to-do list when the next action becomes significantly unclear.
- basically what the core of a human being would be mentally when sitting at their computer for long periods of time.

Identity is read into relevant subconscious prompts and the Conscious prompt,
but no workflow branch writes to it. 

Fundamentally, the Identity sets up the core basics of the existance of what the agent is and how it functions like a human. It frames the human-like nature of it's existance so it can understand what it's capable of, how it works, what it is, and a few small core personality traits that make it have a core human-like personality, that would be attributed at birth in a human or early childhood development. Like Personality traits in a human that can not be altered by the human deciding not the be that way. Some people can't choose to not be a creative. They are what they are at the core regardless of what they prefer to be.

4.2 Mutable Agent State

Suggested file:

AGENT_STATE.json

Canonical structure:

{
  "PURPOSE": "",
  "CURRENT_GOAL": "",
  "CURRENT_STEP": "",
  "EMOTION": "Calm",
  "ROLE": "",
  "IMAGE_DESCRIPTION_OR_PROMPT": "",
  "OCR": "",
  "SUBCONSCIOUS_MSG": ""
}


PURPOSE
The broad reason or direction currently chosen by the agent. It's reason for being, for existing. Why it's been brought into existance in relation to its place in the world and history as a whole.

CURRENT_GOAL
The outcome currently being pursued. Like major projects that could take several days or months of human time to complete.

CURRENT_STEP
The immediate part of the goal the agent currently believes it is doing. Like something that a human might do for 20 minutes to an hour.

EMOTION
The emotional state supplied to the next Conscious cycle. Mostly non intense versions like, calm, content, concerned, apreciative, annoyed, but on some rare occasions, could end up being more extreme like terrified, elated, exstatic, loving, hateful. These are something the Concious LLM can be aware of from a mindfulness, 3rd party perspective, like thinking "Oh that's weird. Why am I feeling a bit annoyed at this situation?" So it's not overiding concious behavior.

ROLE
The perspective or working mode used for the next decision, such as
brainstormer, evaluator, executor, songwriter, illustrator, or cautious
reviewer. It's like how a human writer will be in flow creative mode, and then switch to critical editor mode. Max 10 words.

The IMAGE_DESCRIPTION_OR_PROMPT, OCR, and SUBCONSCIOUS_MSG are edited by different branches in different ways, and later, the new LAST_RESPONSES entry is constructed using these. The reason why they are written here is because this can be written to by any branch, and 1 single read can get the value regardless of which branch it came from. With "Set" and "Get" nodes. They can't have 5 set nodes all with the same title and 1 get node. The Concious LLM response can be a Set node because it's only possibly set by 1 single output, and in that case, the Set and Get is less processing.

Purpose, goal, and step are changed only through the Planner branch.
Emotion and role are changed by the Emotion/Role process.


4.3 LTM Recall Reinforcement

Suggested file:

LTM_RECALL_TALLY.json

This file stores pending importance increases for long-term memories recalled
by the Subconscious LTM Retrieval module and supplied to the Thinker.

Canonical structure:

{
  "{timestampID}": {
    "IMPORTANCE": 1
  }
}

Every recalled memory increments its matching tally by a workflow variable,
with a default increment of 1. Repeated recalls accumulate before forgetting
runs.

The tally is kept separately from the embedding bundle so the agent does not
need to rebuild the complete LTM embedding store after every retrieval.

Only memories recalled for the Thinker are reinforced. Similarity searches
performed internally by the LTM Creator for duplicate detection do not
increment the tally, because maintenance activity should not make a memory
important merely by repeatedly checking it.

4.4 Agent Directory and File Contract

DEVELOPMENT SOURCE ROOT

C:\ComfyClaw_Agent_Codex\Agent_files

This is the editable source-of-truth directory used while designing and
testing the modular workflows. It is also the location used for backups
between changes.


Canonical structure:

Agent_files\
|-- IDENTITY.md
|-- PATHS.json
|-- VARS.json
|-- state\
|   `-- AGENT_STATE.json
|-- memory\
|   |-- LAST_RESPONSES.json
|   |-- LAST_RESPONSES_SUB.json
|   |-- STM.json
|   |-- STM_SUB.json
|   |-- LTM.json
|   `-- LTM_RECALL_TALLY.json
|-- prompts\
|   |-- Conscious.md
|   |-- Emotion_Role.md
|   |-- LTM_Creator.md
|   |-- LTM_Query.md
|   |-- Planner.md
|   |-- STM_Summariser.md
|   `-- Thinker.md
|-- media\
|   |-- current\
|   |   `-- current.png
|   `-- pyautogui_assets\
|       |-- bg_img1080p.png
|       |-- overlay_img1080p.png
|       |-- cursor.png
|       `-- cursor_img1080p.png
|-- logs\
`-- Workspace\
    |-- ToDo_List.md
    `-- Downloads\

File roles:

- IDENTITY.md: immutable identity and fundamental personality.
- PATHS.json: named CORE_PATHS and RESOURCE_PATHS objects containing ordered
  relative paths joined to the workflow's one hard-coded ROOT_PATH.
- VARS.json: model names and adjustable workflow limits.
- AGENT_STATE.json: mutable Purpose, Goal, Step, Emotion, Role, IMAGE_DESCRIPTION_OR_PROMPT, OCR, and SUBCONSCIOUS_MSG.
- LAST_RESPONSES.json: newest Conscious-turn snapshots. Its last root entry is
  also the current experience presented to the Conscious LLM.
- LAST_RESPONSES_SUB.json: Same as LAST_RESPONSES.json, but constructed for the Subconcious.
- STM.json: condensed short-term memories.
- STM_SUB.json: Same as STM.json, but constructed for the Subconcious.
- LTM.json: searchable long-term-memory embedding bundle.
- LTM_RECALL_TALLY.json: pending recall-importance increments.
- prompts: independently editable system prompts for each LLM role.
- media\current\current.png: the one physical image available to the agent at
  any time. It initially contains the manually prepared startup image and is
  later overwritten by PyAutoGUI or image generation.
- media\pyautogui_assets: background, overlay, and cursor assets used by the
  PyAutoGUI node.
- logs: optional workflow and error logs.
- Workspace: the visible human-style working directory controlled by the
  agent through the computer interface.

The user manually ensures all required files and directories exist before
running the workflow. Module 1 reads and exposes them; it does not create or
repair missing files.

4.5 Runtime Models and Initial Variables

The initial runtime uses local Ollama providers:

- Ollama base URL: http://127.0.0.1:11434
- Conscious LLM: gemma4:e4b
- Subconscious LLM roles: gemma4:e4b
- Planned LLM upgrade: gemma4:12b
- Embedding model: qwen3-embedding

Initial VARS.json:

{
  "OLLAMA_BASE_URL": "http://127.0.0.1:11434",
  "CONSCIOUS_LLM_MODEL": "gemma4:e4b",
  "SUBCONSCIOUS_LLM_MODEL": "gemma4:e4b",
  "EMBEDDING_MODEL": "qwen3-embedding",
  "LAST_RESPONSES_MAX": 3,
  "STM_MAX": 10,
  "LTM_MAX_ENTRIES": 10,
  "LTM_ENTRY_COUNT": 0,
  "LTM_MAX_WINDOW": 3,
  "LTM_RETRIEVAL_TOP_K": 3,
  "LTM_RECALL_INCREMENT": 1,
  "LTM_FORGET_THRESHOLD": 0
}

LTM_MAX_ENTRIES is deliberately 10 during testing so Sleep/Forgetting can be
observed frequently. A later production-like value may be 1,000, 10,000, or
more.

LTM_ENTRY_COUNT begins at 0. Module 13 increments it when a new LTM is stored, to get a mostly accurate count without massive processing every cycle.
The Sleep/Forgetting branch converts the full embedding bundle back to JSON only when sleep maintenance actually needs to run.
Sleep branch is triggered when the agent gets tired because of over capacity (LTM_ENTRY_COUNT >= LTM_MAX_ENTRIES + LTM_MAX_WINDOW).
Sleep branch currently double checks if JSON_Count_keys >= LTM_MAX_ENTRIES + LTM_MAX_WINDOW, just in case it's wrong. (sleep branch is allowed to be slow).
Sleep branch updates this LTM_ENTRY_COUNT (sets it to whatever the count from a second JSON_Count_keys is after forgetting entries,
Module 1 must not convert and count a potentially 1,000-10,000-entry LTM bundle on every normal cycle. The sleep branch can.

"LAST_RESPONSES_MAX": 3 and "STM_MAX" apply for both Conscious and Subconscious versions.

LTM_MAX_WINDOW is for identifying when the agent has reached the sleep trigger (LTM_MAX_ENTRIES + LTM_MAX_WINDOW = tired). That way forgetting can just forget until <= LTM_MAX_ENTRIES.


5. MEMORY LEVELS

5.1 Current Experience and Active Image

The last root entry in
LAST_RESPONSES.json is the current experience presented to the Conscious LLM.

The agent has one physical image file:

\\Agent_files\media\current\current.png

The Last Responses does not contain this path because the image is always provided separately from the chat history. Its Last Responses only contains QUERY.IMAGE_DESCRIPTION_OR_PROMPT, generated when the
image is generated as well as the OCR or "imagined" to describe the image. Module 2 connects the path to
`LLMCall.image_file_path` with `media_conversion` set to `base64`.

If PyAutoGUI captures a fresh screenshot or image generation creates an
imagined image, its save operation immediately overwrites `current.png`.
Therefore the old image cannot be described after that action. Its new description
must must be updated in preparation for the next appended Last Responses entry.

During rollover, Module 10 first constructs the appended entry using its
already-stored Conscious response (like a PyAutoGUI command), IMAGE_DESCRIPTION_OR_PROMPT, The OCR, and the Subconcious response. This is constructed 2 different ways for the 2 different versions (Concious and Subconcious).

The newly appended Last Responses entry receives the constructed data. If no branch produced a new image,
`current.png` remains unchanged and its existing description may be reused.

Consequently:

- Consciousness can see one image at a time.
- Last Responses entries preserve reconstructed image descriptions,
  not historical image files.
- Full OCR or the full image-generation prompt can remain available for all Last Responses entries.
- No image rotation, renaming, historical-image loading, or deletion is
  required for the prototype.

This models human visual attention and reconstruction: the present image is
experienced directly, while previous images are remembered through
descriptions and may later be re-imagined as newly generated images. Image generator module uses fixed seed so the prompt will always reveal the same image.

5.2 Last Responses

LAST_RESPONSES.json contains no more than three (variable set in VARS.json) full recent Conscious-side
chat turns.

The Conscious LLM is prompted as an assistant continuing a conversation with
the harness/subconscious/body as the user. The "user" presents the current
world situation and asks for the next conscious instruction. The Conscious
LLM writes the RESPONSE.

LAST_RESPONSES is therefore chat history, not a dashboard. It deliberately
does not store Emotion, Role, Purpose, Goal, or Step. Emotion and Role live in
AGENT_STATE.json and are added separately to the Conscious prompt. Purpose
and Goal are available to the subconscious/planner/thinker and only reach
Consciousness when the agent asks for them or when the subconscious injects
them as a useful message.

{
  "{timestampID}": {
    "RESPONSE": "",
    "QUERY": {
      "IMAGE_DESCRIPTION_OR_PROMPT": "",
      "OCR": "",
      "SUBCONSCIOUS_USER": ""
    }
  }
}

SUBCONSCIOUS_USER is the harness/subconscious message that frames the current
world state as a user query to the Conscious LLM. It may be a general prompt
such as "What should I do next? Or do you have a Request or Suggestion?", a body-result report such as "Your
PyAutoGUI command worked. What should I do next? Or do you have a Request or Suggestion?" or something else.

Branch modules may construct this message from small reusable text templates
and branch-specific values. For example, the body branch may report the
previous PyAutoGUI command result seem to have worked and ask what to do next, while the Thinker text branch may generate an image using an image prompt tool call but the SUBCONSCIOUS_USER message will be harness generated as something like "I imagined this image. What should I do next? Or do you have a Request or Suggestion?" The Emotion and Role still remain outside the chat history in AGENT_STATE.json.

The current prototype uses one Conscious-side LAST_RESPONSES and one
Conscious-side STM. A separate Thinker-side history (LAST_RESPONSES_SUB and STM_SUB) has been added since the subconscious role needs its own independent chat continuity. 

For Conscious LLM it MUST have its own LAST_RESPONSES and STM. For all Subconscious work, there must be available a LAST_RESPONSES_SUB and STM_SUB. For some Subconscious work like LTM creation, only 1 is needed since we don't have 2 sets of LTM, however, at this stage, it's uncertain if it's STM or STM_SUB that's needed. Testing is needed to determine which one. Just use the get node with whatever seems appropriate (with _SUB or without) and I can just switch it to whatever I need. The crucial part is the get node for all Subconscious work going into the prompt as either LAST_RESPONSES_SUB or STM_SUB and if it's wrong, it's only 2 button clicks or so to fix it. 

For the newest active entry in LAST_RESPONSES, QUERY.IMAGE_DESCRIPTION_OR_PROMPT describes that current.png file. For completed historical entries, QUERY.IMAGE_DESCRIPTION_OR_PROMPT remains as the
preserved description of what was visually experienced.

For a real desktop screenshot, QUERY.OCR contains the desktop OCR. For an imagined image, QUERY.IMAGE_DESCRIPTION_OR_PROMPT contains
the generation prompt and QUERY.OCR is "Imagined". This distinguishes reality from imagination.

The first manually prepared entry points to:

\\Agent_files\media\current\current.png

The initial contents of `current.png` depicts a blurry desktop with an black mask layer in the shape of
opening eyes, for a waking up POV. The manually prepared STARTUP entry
includes a matching QUERY.IMAGE_DESCRIPTION_OR_PROMPT. Together they guarantee that
Module 1 never needs a missing-image or missing-description branch.

The three (variable set in VARS.json) events retain rich text context so the agent can combine
information across several observations. Only the newest image is visible,
but the preceding events retain full OCR and their reconstructed image
descriptions.

When a fourth event is added (if LAST_RESPONSES_MAX in VARS.json is three), the oldest event is passed to the STM Summariser and then later in cleanup, removed from Last Responses. If Last Responses is still at or below LAST_RESPONSES_MAX, STM creation is skipped and the workflow continues toward cleanup.

5.3 Short-Term Memory

STM.json contains no more than ten condensed chat-history turns (variable set in VARS.json).

STM keeps the same Conscious-side conversation perspective as LAST_RESPONSES,
but strips the heavy detail from the OCR and the IMAGE_DESCRIPTION_OR_PROMPT. It should read like a compact previous chat history, not like a metadata log. OCR and the IMAGE_DESCRIPTION_OR_PROMPT are combined and the unnecessary details are condensed into a vague overall description. Crucial details are kept explicitly intact.

Each STM entry preserves:

- The harness/subconscious user message that mattered.
- A compact scene summary combining the image description with only the
  crucial OCR or image-generation prompt details.
- The Conscious RESPONSE or instruction.

STM does not store Emotion, Role, Purpose, Goal, Step, or importance. The LTM
Creator judges importance later from the condensed content and surrounding
memory context.


{
  "{timestampID}": {
    "RESPONSE": "",
    "QUERY": {
      "SCENE_SUMMARY": "Desktop screenshot of... | Imagined image of..."
      "SUBCONSCIOUS_USER": ""
    }
  }
}


SCENE_SUMMARY, if it's about an imagined image, must contain "Imagined". This preserves the distinction between perceived reality and
imagination without a separate source key.


When an eleventh STM entry is present (if STM_MAX in VARS.json is ten), the oldest STM entry becomes the main
focus for LTM evaluation. If STM is still at or below STM_MAX, LTM creation is skipped and the workflow continues toward cleanup.

5.4 Long-Term Memory

Long-term memories are searchable embedding records. A memory has one or two
core category keywords selected from:

- insight
- concept
- process
- relationship
- event
- person
- place

It also has subject keywords like if it's about "Bob's Name", then "Bob's Name" would be a keyword. 1-3 of these. Then 1-3 association keywords. Like "Family" or "Jane's brother".

A stored LTM contains at least something like:

{
  "2026-06-18T07:14:35+00:00": {
    "SCENE_SUMMARY": "The chat message showed that Bob replied with his last name as 'Smith'",
    "CATEGORIES": "insight, person, Bob's Name, Family",
    "IMPORTANCE": 10,
    "INSIGHTS": "Bob's last name is Smith which means he could be part of the Jane Smith's family and Jane's brother."
  }
}

CATEGORIES key contains a string with 1-2 core category keywords, plus 1-3 subject keywords, plus 1-3 association keywords. The example above is
an insight associated with a person. However it should also include 1-3 keywords that identify the memory, like "Bob, last name" and 1-3 related content, association keywords like "Jane's brother". The LLM doesn't have to get this perfect but the point of this is to have 1 string of keywords that can help for LTM query without having too many distracting key/value pairs.

INSIGHTS is where the LTM Creator adds notes to the memory based around the context of what has happened since. Maybe a link is broken so the insights are that the link is broken and that another website might be needed to find the information. The other LTM website could already be known as a possible relationship. It could be linked to another process where a missing link was detected in the past and worked around. Maybe there is a work around process in the STM which worked.

When STM exceeds STM_MAX, the LTM Creator first evaluates the oldest STM candidate using:

- Immutable Identity.
- Purpose, goal, and current step.
- The last responses.
- The current image.
- The remaining STM.

It either:

- Produces "Nothing new", causing no LTM to be stored, or
- Produces one candidate LTM record.

If a candidate LTM record is produced, that generated memory is used as the embedding query against the LTM store. This matters because LTM is mainly insight and keyword shaped; the raw STM entry is not always the best search text for duplicate detection.

A second LLM then compares the generated memory against the LTM query results. If the generated memory is significantly different and contains something new, it is appended to the LTM embedding store. If it is significantly similar to existing LTM results, it is skipped.

The oldest candidate is removed from the STM in cleanup, in either case, keeping STM bounded at ten (variable set in VARS.json).

When a LTM is appended to the embeddings, the VARS.LTM_ENTRY_COUNT is incremented to match the number of LTM entries in the embeddings. The value allows for the determination of when the LTM is overloaded without needing to convert the embeddings into JSON every time, and then counting the root keys every time which is seriously process intensive when there could be 9999 entries.

5.5 Recall Reinforcement and LTM Sleep/Forgetting

LTM forgetting is a voluntary sleep process. Exceeding the memory limit does
not automatically run maintenance or take control away from the Conscious
mind.

Instead:

1. The Emotion/Role process receives the current LTM count and configured
   limit.
2. Excess memory pressure may contribute to a tired, mentally overloaded, or
   sleep-seeking Emotion.
3. The Conscious LLM experiences that Emotion and may think that it should
   sleep.
4. The Planner decides whether the Conscious RESPONSE genuinely implies a Sleep
   action.
5. Only a Planner Sleep action runs this forgetting branch.

This models a person becoming tired, consciously deciding to sleep, and then
allowing subconscious memory maintenance to occur. Tiredness is an influence,
not a command. The Conscious LLM may ignore it.

Workflow variables:

- LTM_MAX_ENTRIES: maximum number of long-term memories.
- LTM_RECALL_INCREMENT: amount added to the recall tally for each retrieval;
  default 1.
- LTM_FORGET_THRESHOLD: normalized importance eligible for deletion; default
  0 so the oldest memories that are <= 0 importance are removed until the number of memories is <= the LTM_MAX_ENTRIES.
- LTM_MAX_WINDOW: to separate the onset of requiring sleep, from the state of not being overloaded with LTM entries.
- LTM_ENTRY_COUNT is incremented by LTM creator, and reset by sleep (JSON count keys)

When Sleep is selected and the LTM root-key count is at or below LTM_MAX_ENTRIES:

- No memory is removed.
- The existing embedding bundle is preserved.
- LTM_RECALL_TALLY.json remains pending so its reinforcement is not lost.
- The sleep branch reports that no forgetting was required. SUNCONSCIOUS_MSG = "I tried to sleep. What should I do next? Or do you have a Request or Suggestion?" 
- The workflow emits its normal sleep-completion trigger.

When Sleep is selected and the LTM root-key count exceeds LTM_MAX_ENTRIES:

1. Convert the LTM embedding bundle back into its JSON memory records.
2. Add matching values from LTM_RECALL_TALLY.json to each recalled memory's
   IMPORTANCE using its stable timestamp ID.
3. Find the lowest resulting IMPORTANCE value.
4. Subtract that lowest value from every memory's IMPORTANCE and clamp the
   results between 0 and 99.
5. Remove memories whose normalized IMPORTANCE is less than or equal to
   LTM_FORGET_THRESHOLD until the root-key count is at or below
   LTM_MAX_ENTRIES.
6. Rebuild the complete embedding bundle from the retained JSON memories.
7. Overwrite the stored LTM embedding bundle.
8. Write the retained root-key count to VARS.LTM_ENTRY_COUNT.
9. Clear LTM_RECALL_TALLY.json only after the rebuilt bundle is written
   successfully.

Subtracting the lowest value preserves the relative importance differences
while guaranteeing that at least one memory becomes the least-important
candidate. Under normal operation, only one new LTM can be created in a cycle,
so an over-capacity store will be overloaded by as many time the new LTM entries are created before the next sleep branch is selected. To stop this being tired all the time, the tired value or the forgetting value have to create space between the two. The tired trigger will not kick in until LTM_MAX_ENTRIES + LTM_MAX_WINDOW. The trigger is greater than the optimal capacity, to allow a significant amount of entries to be removed for each sleep, and so that the tired trigger isn't triggered with 1 new LTM, and then only 1 being removed by a "nap" and then  triggered with 1 new LTM etc over and over. The window allows some build up before a more massive forggeting spree.

Frequently recalled memories (recalled by the thinker) become harder to forget. Memories that are
initially important but never recalled can gradually become relatively less
important as useful memories receive reinforcement.

If pruning cannot reach the configured maximum, the workflow will
overwrite the original embedding bundle with whatever pruning it could accomplish after applying the recall tally values to the existing LTM entries.
It may instantly get tired again and then delete one at a time until it gets back to normal. An LTM_FORGET_THRESHOLD of 0 with LTM_MAX_ENTRIES 9999 will easilly remove about 100 entries since many will be equal to the lowest value. Whereas LTM_MAX_ENTRIES 10 will only delete 1. Therefore, and LTM_FORGET_THRESHOLD of 5 to 10 is much more forgiving allowing many more oldest memories to be removed, ensuring sleep cycles are much more effective. 

The sleep result becomes the immediate subconscious event, such as:

-  "I just woke up from my sleep. What should I do next? Or do you have a Request or Suggestion?"

The desktop is not recaptured during Sleep. The previous screenshot and OCR
remain the latest real-world sensory state.

For future versions, dreaming could be implimented where the LTM entries can be linked through category accosiation and replationship association to string long term memories together, and feading each one as a scene summary into the STM to then look for connections in the STM that could then be used to update the LTM entries. Things like new information that is inaccurate in an older LTM entry. Or updating an old LTM entry to have a relationship with a new LTM. The STM will remain intact so that upon waking up, the concious LLM will remember the weird dream of a strange LTM order of events. This dreaming is not included in the prototype though.


6. CONSCIOUS INPUT

The Conscious LLM receives a focused view of the mind, including:

- Immutable Identity.
- Current Step from AGENT_STATE.json.
- Current Emotion from AGENT_STATE.json.
- Current Role from AGENT_STATE.json.
- Up to ten condensed STM chat turns (variable set in VARS.json).
- Up to three rich Last Responses chat turns (variable set in VARS.json).
- The single active image from the most recent cycle.
- Clear instructions for how to respond with either PyAutoGUI commands and wait(seconds), or a general suggestion to the Subconcious like change goal or purpose or the next step or requesting LTM information or requestion and imagined image or just asking the Subconcious a question.

The Conscious LLM is prompted as an assistant helping a user who represents
the harness/subconscious/body. This matches normal LLM chat training: the
user presents the screen, OCR, and subconscious request; the assistant
provides the next RESPONSE.

The Concious LLM is instructed that the role, emotion, and current
SUBCONSCIOUS_USER message etc, are suggestions, not the rule. If the Concious LLM
chooses to ignore the Subconcious suggestions, that's fine.

Completed Last Responses entries do not keep image paths. They retain
reconstructed image descriptions or image prompts, plus OCR as text history.

The Conscious LLM is not directly given the entire LTM store. Long-term
memory reaches consciousness through subconscious retrieval and the Thinker. 
The Conscious LLM asks for LTM information, the LTM retriever retrieves entries, the thinker converts the LTM into a SUBCONSCIOUS_USER message and it's fed into the LAST_RESPONSES so the next cycle presents it to the Conscious LLM.

The Conscious response should normally remain under about 25 words and express only
the most crucial immediate action or thought.


7. CONSCIOUS OUTPUT AND ROUTING

The Conscious output is plain text, not JSON. LLM training knows all the PyAutoGUI commands intuitively. The only PayAutoGUI command it doesn't know is wait() which is explained in the Conscious.md prompt.

7.1 Body-command path

The harness checks the response for closing parenthesis. Text_Cleaner node first removes any fences if they exist, then Text_Gate can allow if ends with ).

If ends with ), the response is treated as a function-style body command
and sent to the PyAutoGUI node. So if it does something like this:

```markdown
Use wait(5) command
```
then the fences are removed and text gate returns false because "command" doesn't end with )

But:
```markdown
Use wait(5)
```
will return an error because "Use wait(5)" won't be recognised by PyAutoGUI.

Examples:

click(742,381)
write("hello")
press("enter")
scroll(-400)
wait(5)

The Conscious prompt (Conscious.md) strictly explains this to the LLM, instructing the model not use parenthes unless it's a PyAutoGUI command, so thought text is not accidentally routed as a command. Both ocr_output and error_string go into a Prompt_combine and that will then be sored in AGENT_STATE OCR. One will be "" and the other will be text. So if the command fails, error_string will become the OCR message. 

The PyAutoGUI node:

- Performs the requested action or wait action.
- Captures the resulting desktop state via:
    - Produced a new screenshot and overwrites current.png.
    - Produced new OCR JSON.
- Produces any error information.

This becomes the immediate event for downstream emotion and memory processing.

The PyAutoGui iamage is saved directly over the Current.png, and once it's saved, it's them loaded into the body branch LLM to be described.

A message "What should I do next? Or do you have a Request or Suggestion?" is saved into the AGENT_STATE as SUBCONSCIOUS_MSG
The body branch LLM should describe the image and that response is stored in the AGENT_STATE as IMAGE_DESCRIPTION_OR_PROMPT, and the PyAutoGui ocr output is stored in the AGENT_STATE OCR. 

7.2 Internal-thought path

If the response does not end with ), it is treated as a natural
thought and sent to the Planner.

Examples:

- What was Bob's address?
- Where am I up to?
- I should make writing the report my current goal.
- This approach feels wrong.
- Maybe the red design would work better.


8. SUBCONSCIOUS PLANNER

The Planner receives:

- Immutable Identity.
- Current agent state.
- STM.
- Last Responses.
- Current.png
- The Conscious RESPONSE or thought.

The Planner has exactly five possible actions:

- No_Update
- Update_Purpose
- Update_Current_Goal
- Update_Current_Step
- Sleep

Canonical output:

{
  "TOOL": "No_Update",
  "CONTENT": ""
}

or:

{
  "TOOL": "Update_Current_Goal",
  "CONTENT": "The complete replacement goal"
}

or:

{
  "TOOL": "Sleep",
  "CONTENT": ""
}

Rules:

- The Planner performs at most one action.
- An update VALUE is the complete replacement value.
- No_Update is expected for most questions and ordinary thoughts.
- Sleep is selected only when the Conscious RESPONSE proposes or clearly implies
  sleeping, resting, or allowing memory forgetting to run.
- The Planner does not select Sleep for any other reason since it has no clue if memory is over capacity.
  The Conscious mind must first express the intention.
- Changing Purpose does not automatically clear or rewrite Goal or Step.
- Changing Goal does not automatically clear or rewrite Step.
- The agent may recognise and resolve resulting inconsistencies during later
  Conscious cycles.
- The Planner's only affect to the AGENT_STATE.json is changing the PURPOSE, CURRENT_GOAL, or CURRENT_STEP.

8.1 State-update branch

If the Planner selects an update:

- Only the selected AGENT_STATE.json key's value is replaced.
- LTM query generation is skipped.
- LTM retrieval is skipped.
- The Thinker is skipped.
- The state update becomes the immediate event and supplies a concise next
  SUBCONSCIOUS_USER message such as "Current goal updated. What should I do
  next?"
- Processing continues to Emotion/Role and memory.

A message for the corresponding update like, "I updated my purpose. What should I do next? Or do you have a Request or Suggestion?" is saved into the AGENT_STATE as SUBCONSCIOUS_MSG

8.2 No_Update branch

If the Planner selects No_Update:

- The Conscious RESPONSE or thought must continue to LTM query generation.
- LTM retrieval must run.
- The Thinker must run.

8.3 Sleep branch

If the Planner selects Sleep:

- Purpose, Goal, Step, Identity, and Role are not directly changed.
- LTM query generation is skipped.
- LTM retrieval is skipped.
- The Thinker is skipped.
- The LTM Sleep/Forgetting module runs.
- The sleep result becomes the immediate subconscious event. "I just woke up from my sleep. What should I do next? Or do you have a Request or Suggestion?"
- Processing continues to Emotion/Role and memory.

The message "I just woke up from my sleep. What should I do next? Or do you have a Request or Suggestion?" is saved into the AGENT_STATE as SUBCONSCIOUS_MSG

9. SUBCONSCIOUS LTM RETRIEVAL

The LTM Retrieval LLM decides what memories would be useful for responding to
the Conscious RESPONSE or thought.

It receives:

- Immutable Identity.
- Purpose, goal, and current step.
- STM.
- Last Responses.
- The Conscious RESPONSE or thought.

It produces a focused embedding query describing both the insight or concept,
process, relationship, event, person, place, category and extra information that may help the Thinker.

The query should be concise, with a maximum target of 50 words.

The embedding query always runs on the No_Update thought branch. It returns
approximately the three (LTM_RETRIEVAL_TOP_K) most relevant LTM entries. The Thinker may ignore
irrelevant entries, but it must be given potentially useful memories before
answering consciousness.

After the query results are converted back into keyed LTM JSON, every returned
timestamp ID is added to or incremented in LTM_RECALL_TALLY.json. The tally
write must complete before the Thinker branch is considered finished, but the
retrieved memories can be passed to the Thinker without rebuilding the LTM
embedding bundle.


10. SUBCONSCIOUS THINKER

The Thinker receives:

- Immutable Identity.
- Complete mutable agent state.
- STM.
- Last Responses.
- The Conscious RESPONSE or thought.
- The recalled LTM entries.

Its purpose is to create a brief subconscious flash: an answer, idea,
warning, memory fragment, association, or imagined visual that can enter the
Conscious mind on the next cycle.

The Thinker has two strict output modes:

{
  "TOOL": "USE_TEXT",
  "CONTENT": "A brief subconscious spark of no more than 30 words."
}

or:

{
  "TOOL": "GENERATE_IMAGE",
  "CONTENT": "A prompt describing the imagined image, no more than 30 words."
}

10.1 Text branch

The CONTENT is saved into the AGENT_STATE as SUBCONSCIOUS_MSG. The CONTENT will become the next QUERY.SUBCONSCIOUS_USER message for the
Conscious-side chat history. 

10.2 Image branch

The initial modular workflow will use a Prompt_Combine placeholder labelled
"Image generation". Just put this placeholder in there and leave the rest to me. I'll do the Image generator workflow and stick it in there to overwrite the Current.png the instant it generates an image.

The desktop is not recaptured merely because the agent imagined an image. 

The CONTENT is saved into the AGENT_STATE as IMAGE_DESCRIPTION_OR_PROMPT, and the AGENT_STATE OCR is edited to be "Imagined"
The SUBCONSCIOUS_MSG is saved into the AGENT_STATE as "I imagined this image. What should I do next? Or do you have a Request or Suggestion?"

11. SUBCONSCIOUS EMOTION AND ROLE

All four main branches converge here:

- A PyAutoGUI action or wait.
- A Planner state update.
- A Planner Sleep result.
- A Thinker text or image result.

The Emotion/Role LLM receives (After LAST_RESPONSES is updated:

- Immutable Identity.
- Purpose, goal, and current step.
- STM.
- Last Responses. 
- Current LTM entry count (LTM_ENTRY_COUNT).
- Configured LTM maximum (worked out by LTM_MAX_ENTRIES + LTM_MAX_WINDOW).

NOTE: Here, the Last Responses may include the SUBCONSCIOUS_MSG of the sleep branch, if it just woke up, in order to make it clear that it just woke up from the sleep. Clarity about the SUBCONSCIOUS_MSG wording for LAST_RESPONSES_SUB versus LAST_RESPONSES will be worked out later in testing once the workflow is created. This allows for the status of something like just waking up, to alter the emotion to something like Refreshed. If ther are issues with wording created by the harness, not being fit to the other LAST_RESPONSES or LAST_RESPONSES_SUB file, a simple Text_Gate can detect the harness SUBCONSCIOUS_MSG and send and overide SUBCONSCIOUS_MSG to the other LAST_RESPONSES or LAST_RESPONSES_SUB file. Again, I can work this out later. The input of LAST_RESPONSES or LAST_RESPONSES_SUB into this module can be worked out later. The Get node can just be LAST_RESPONSES at first. I'll change it to LAST_RESPONSES_SUB if need be later.

It determines how the event should affect the next conscious decision.

LAST_RESPONSES must be updated before this so that the chat history is complete and more easy to read for the Emotion and Role to be more clearly inferred by the LLM.

Canonical output:

{
  "EMOTION": "Really Calm",
  "ROLE": "Focused file organiser keeping the visible workspace tidy."
}

Most Emotions should remain emotionally balanced unless the event justifies a
strong reaction. This is outlined in the prompt file.

When LTM is over capacity, the Emotion/Role LLM may choose an Emotion such as
"Tired", or "Exhausted". This lets the Conscious
LLM notice fatigue and decide whether to sleep. It is not required to choose
tiredness, and tiredness never mechanically routes the workflow.

The harness writes both values into AGENT_STATE.json. These values influence
the next Conscious cycle but do not block any action. 


12. MEMORY PROCESSING

12.1 Record the immediate event

The Concious LLM response is recorded in a Set node titled NEW_CONSCIOUS_RESPONSE. The rest from the branches is recorded in the AGENT_STATE.json.

The newest entry that will be appended to LAST_RESPONSES, and the newest SUB entry that will be appended to LAST_RESPONSES_SUB. These represents the current experience.

Depending on if it's LAST_RESPONSES or LAST_RESPONSES_SUB, it will have a different order and different content. The linear timing of events is like this:
Linear Process:
Subconcious -> Concious -> results -> Subconcious -> Concious -> results -> Subconcious -> Concious -> etc. 

So this is the order of information in the LAST_RESPONSES or LAST_RESPONSES_SUB. The difference is where the process is up to, and the previous three pieces of the process. If it's up to the Concious LLM, then in the above Linear Process, it's: Concious -> results -> Subconcious -> and then back to the Concious LLM's turn. If it's up to the Subconscious LLM, then in the above Linear Process, it's: Subconcious -> Concious -> results -> and then back to the Subconscious LLM's turn. So the data has to be in that order. The odd thing is, the results are always the content from the relative User as a part of the Query. The concious LLM is looking at all the recent input it hasn't seen since it last responded (results -> Subconcious ->) and responding to that as a query. The Subconcious LLM is looking at all the recent input it hasn't seen since it last responded (Concious -> results ->) and responding to that as a query. 

12.1.1 LAST_RESPONSES for the Conscious LLM:

The LAST_RESPONSES is for the Conscious LLM, meaning the last thing will be the Subconscious User QUERY (patially from the SUBCONSCIOUS_MSG in the AGENT_STATE), but also the new IMAGE_DESCRIPTION_OR_PROMPT and the OCR, that is a direct result of the routed Concious LLM response running through the branches. 

EXAMPLE OF LAST_RESPONSES (Conscious LLM's chat history)
{
  "2026-06-08T10:15:01": {
    "RESPONSE": "doubleclick(456,245)",
    "QUERY": {
      "IMAGE_DESCRIPTION_OR_PROMPT": "A text editor is open with notes about Module 2 prompt design.",
      "OCR": "Module 2 - Conscious Prompt... LAST_RESPONSES... STM...",
      "SUBCONSCIOUS_USER": "What should I do next? Or do you have a Request or Suggestion?"
    }
  },
  "2026-06-08T10:15:08": {
    "RESPONSE": "type(\n\nI think the conscious LLM needs a chat history too...)",
    "QUERY": {
      "IMAGE_DESCRIPTION_OR_PROMPT": "The discussion now focuses on using LAST_RESPONSES as chat history.",
      "OCR": "... I think the conscious LLM needs a chat history too...",
      "SUBCONSCIOUS_USER": "What should I do next? Or do you have a Request or Suggestion?"
    }
  }
}

Imagine the Concious LAST_RESPONSES, as being "LLM response -> User query" Where the LLM is the Conscious LLM response, and the User is the uploaded image and document and text query from the Subconcious. This is the linear order. Subconcious -> Concious -> results -> Subconcious -> ????

12.1.2 LAST_RESPONSES_SUB for the Subconscious LLM:

The LAST_RESPONSES_SUB is for the Subconscious LLM, meaning the last thing will be the Conscious User QUERY (patially from the Get node, with the title NEW_CONSCIOUS_RESPONSE), but also the new IMAGE_DESCRIPTION_OR_PROMPT and the OCR, that is a direct result of the routed Concious LLM response running through the branches. 

EXAMPLE OF LAST_RESPONSES_SUB (Subconscious LLM's chat history)
{
  "2026-06-08T10:15:01": {
    "RESPONSE": "Your PyAutoGUI Command worked.",
    "QUERY": {
      "CONSCIOUS_USER": "Give me some Subconscious-type message. I did this PyAutoGUI command: type(\n\nI think the conscious LLM needs a chat history too...)",
      "IMAGE_DESCRIPTION_OR_PROMPT": "The discussion now focuses on using LAST_RESPONSES as chat history.",
      "OCR": "... I think the conscious LLM needs a chat history too..."
    }
  },
  "2026-06-08T10:15:08": {
    "RESPONSE": "Your PyAutoGUI Command worked.",
    "QUERY": {
      "CONSCIOUS_USER": "Give me some Subconscious-type message. What is the main goal again?",
      "IMAGE_DESCRIPTION_OR_PROMPT": "The discussion now focuses on using LAST_RESPONSES as chat history.",
      "OCR": "... I think the conscious LLM needs a chat history too..."
    }
  }
}

Imagine the Subconscious LAST_RESPONSES_SUB, as being "LLM response -> User query" Where the LLM is the Subconscious LLM response, and the User is the uploaded image and document and text query from the Concious. However, this time, the text query from the Concious has to be before the results since that's the linear order of events. Concious -> results -> Subconcious -> Concious -> results -> ????

12.1.3 Flow of the Memory process.

Module 2 builds the Concious LLM prompt using the LAST_RESPONSES and STM chat
history, plus current Emotion/Role/Step from AGENT_STATE.json, to build the
Conscious prompt. This is the LAST_RESPONSES and STM from the previous turn.

After the Conscious LLM responds, Module 2 uses a Set node to store its output (Set node title = NEW_CONSCIOUS_RESPONSE). This is for fast processing. This is because later, Module 10 uses a Get node (title = NEW_CONSCIOUS_RESPONSE), along with other data in AGENT_STATE to create the new entry that is appended to the LAST_RESPONSES.

After Module 2 sends the response to the branches, the branch flow creates the results (what the subconcious did in regard to the Conscious LLM's response). These results of this turn are captured in the AGENT_STATE.json.
This completes the content generation of the turn and preserves the experience of the Conscious LLM's response and results.

- The screenshot or imagined image presented to the Conscious LLM directly overwrites the path.
- A generated description of that image, generated by vision LLM. "Describe this image in under 25 words."
  PyAutoGUI image output can be described in the body bracnh by an LLM to get the image description. 
  Body branch (PyAutoGUI) stores the description in AGENT_STATE as IMAGE_DESCRIPTION_OR_PROMPT due to 
  set nodes only having 1 title and not being able to be set from different branches.
  Image Generation branch just stores the image prompt in AGENT_STATE IMAGE_DESCRIPTION_OR_PROMPT. 
- The OCR or image-generation prompt presented with it. Either by PyAutoGUI stored in AGENT_STATE OCR, or if image generator branch "Imagined" is stored.
- The SUBCONSCIOUS_USER message that will be presented to the Conscious LLM. Whichever branch response that's necessary, stored in AGENT_STATE as SUBCONSCIOUS_MSG. 
- The Conscious response itself which can be Set since there aren't multiple possible Conscious responses.

The selected body, state-update, Sleep, or Thinker branch then creates the
next image/OCR/prompt and the next SUBCONSCIOUS_USER message. PyAutoGUI and
image generation save a produced image directly over `current.png` as part of
their own operation. 

Module 10 performs the rollover in this order:

1. Read the AGENT_STATE IMAGE_DESCRIPTION_OR_PROMPT, OCR, and SUBCONSCIOUS_MSG.
2. Prompt Combine all the data in a LAST_RESPONSES format, and a LAST_RESPONSES_SUB format.
3. Append the LAST_RESPONSES and LAST_RESPONSES_SUB with the newest Last Responses entry for each.
4. Write the LAST_RESPONSES and LAST_RESPONSES_SUB.

Emotion/Role module creates the Emotion and Role for the next Conscious prompt and
saves them to AGENT_STATE.json. They are not written into Last Responses.

That new last root entry in LAST_RESPONSES becomes the most current experience for the next cycle.
The prior entry remains a completed historical turn (as if scrolling up to an older message in the chat history).

The event should identify what branch flow makes up the results, so later memory processing does not confuse a thought, state change, imagined
image, wait, and desktop action. Things like "I just woke up" reveals that it went through a sleep branch. Something like "I imagined this image" reveals that the image description is of a generated image (and the OCR reads "Imagined" too for extra clarity). The selected Branch writing to AGENT_STATE, means it controls what is written into OCR.
Confusing reality with imaginary content could produce a psychosis-like failure where the agent may remember imagination
as desktop reality.

12.2 Convert old Last Response to STM

When Last Responses exceeds LAST_RESPONSES_MAX in VARS.json:

- Select the oldest Last Responses event.
- Use its existing QUERY.IMAGE_DESCRIPTION_OR_PROMPT; no historical image file is
  loaded.
- Combine the description with a short summary of the crucial OCR or
  image-generation prompt, including whether it was imagined or an actual
  desktop screenshot.
- Preserve the useful QUERY.SUBCONSCIOUS_USER message.
- Preserve the Conscious RESPONSE.
- Append this compact chat turn SCENE_SUMMARY to STM using QUERY.SCENE_SUMMARY and SUBCONSCIOUS_USER and RESPONSE.

When Last Responses is at or below LAST_RESPONSES_MAX, skip STM creation and continue toward cleanup.

12.3 Convert old STM to LTM or discard it

When STM exceeds STM_MAX in VARS.json:

- Select the oldest STM entry.
- Evaluate whether it is worth turning into a candidate LTM insight, concept, process,
  relationship, event, person, or place.
- If the LTM Creator returns "Nothing new", skip LTM storage.
- If the LTM Creator returns a candidate memory, use that generated memory as the
  embedding query against the existing LTM store.
- Compare the generated memory with the LTM query results using a second LLM.
- Append one LTM embedding only if the generated memory is significantly different
  and contains something new.
- Update VARS.LTM_ENTRY_COUNT only after the new LTM embedding is written.

When STM is at or below STM_MAX, skip LTM creation and continue toward cleanup.

12.4 Cleanup
The Cleanup module at the end will remove any over-capacity entries in LAST_RESPONSES, LAST_RESPONSES_SUB, STM, and STM_SUB.


13. COMPLETE AGENT CYCLE

STARTUP

1. Load providers, paths, Identity, Agent State, memory files, and prompts.
2. Read the manually prepared STARTUP entry from Last Responses.
3. Load its guaranteed `media\current\current.png` IMG_PATH as the first active
   image.

REPEATING CYCLE

1. Build the Conscious prompt.
2. Run the Conscious LLM.
3. Route the response.

BODY PATH

4A. Send the command, including wait(seconds), to PyAutoGUI.
5A. PyAutoGUI immediately saves the fresh screenshot over `current.png` and
    returns its OCR and result.
6A. Use this as the immediate event for downstream processing.

Creates the necessary image descriptions, OCR, and SUBCONSCIOUS_MSG as required.

INTERNAL PATH

4B. Send the natural thought to the Planner.
5BA. If one state update is selected, write only that state key and use the
    update as the immediate event, skipping the LTM query and thinker.
5BB. If Sleep is selected, run LTM Sleep/Forgetting and use the sleep result
     as the immediate event, skipping the LTM query and Thinker.
5BC. If No_Update is selected, run the LTM query and Thinker.
6BC. Retrieve approximately three relevant LTMs (number set as a workflow variable).
7BC. Run the Thinker.
8BC. Route the Thinker output to a) text SUBCONSCIOUS_MSG or b) an
     image-generation placeholder that immediately saves over `current.png`.
10BC. Use the Thinker result as the immediate event for a) the
      SUBCONSCIOUS_MSG, or b) the image prompt as the image description and a harnes built SUBCONSCIOUS_MSG.

Each of these creates any necessary image description, OCR, and SUBCONSCIOUS_MSG as required.

CONVERGED PATH

11. Preserve the previous stored image description while completing the
    current Last Responses entry, describe the now-current PNG, and append the
    next experience with the constant image path and its new description.
12. Generate the new Emotion and Role for the next experience and Update AGENT_STATE.json.
13. If Last Responses exceeds three (number set as a workflow variable), convert the oldest event into STM.
14. If STM exceeds ten (number set as a workflow variable), evaluate the oldest STM for LTM creation. 
    New LTM added this cycle cannot affect tiredness/emotion until a later cycle and that's fine. Tiredness is roughly around the max + window limit.
16. Begin the next Conscious cycle.


14. PROPOSED MODULAR WORKFLOWS

The implementation should be built and tested as small workflows. Placeholder
nodes (primitive string for upstream, Prompt_Combine for downstream), will describe connections to upstream and downstream modules.

MODULE 1 - Setup, Paths, Providers, and Persistent Files as read data

Purpose:
Load stable paths, model providers, Identity, Agent State, prompts, and memory
stores, including LTM_RECALL_TALLY.json. Read the last Last Responses root
entry as the guaranteed current experience, expose the single constant
current-image path, and continue directly to Module 2.

Module 1 reads from the ComfyUI Runtime Root and must not create missing files.
It exposes:

- One Ollama LLM provider configured from OLLAMA_BASE_URL and the selected
  gemma4 model. The initial Conscious and Subconscious models are identical,
  but their variable names remain separate so they can diverge later.
- One Ollama embedding provider configured for qwen3-embedding.
- Runtime paths for every state, memory, prompt, media, log, and Workspace
  location.
- The complete Identity and mutable state.
- Last Responses, its newest current entry, STM, LTM, and recall tally
  contents.
- Every adjustable limit from VARS.json.
- The seven role prompt files.

Module 1 uses `LTM_ENTRY_COUNT` from VARS.json and does not convert or count
the complete LTM embedding bundle during ordinary startup.

MODULE 2 - Conscious Prompt and Conscious LLM

Purpose:
Convert LAST_RESPONSES and STM into a chat-history prompt, add the current
Step, Emotion, and Role from AGENT_STATE.json, feed the IMG_PATH into the Conscious LLM image input, and produce one short
plain-text RESPONSE. Keep the result as NEW_CONSCIOUS_RESPONSE (set node) for Module 10;
do not write LAST_RESPONSES.json in this module.

Implementation note from Module 2 testing:
The final Conscious RESPONSE should still be short, but the LLM call needs a
generous `max_output_tokens` value. A 128-token cap prevented the local model
from finishing its thinking/output path. The tested Module 2 workflow uses
`max_output_tokens = 16384`.

MODULE 3 - Conscious Response Router

Purpose:
Detect function-style commands by checking whether the cleaned Conscious
response ends with a closing parenthesis. Route
commands to the body path and other responses to the internal-thought path. 
Uses text_cleaner to exclude fences with start "```markdown" and end "```" and text_gate to detect ends with ")"

MODULE 4 (Router Branch) - PyAutoGUI Body and Sensory Capture: ")" detected = true

Purpose:
Execute PyAutoGUI commands or wait(seconds), immediately save the resulting
screenshot over `media\current\current.png`, then output OCR, command result,
LLM creates a description of the image and edited in the AGENT_STATE
OCR is edited in the AGENT_STATE
SUBCONSCIOUS_MSG is edited in the AGENT_STATE
New AGENT_STATE is saved.

image-updated status, and error data (if any).

MODULE 5 (Router Branch) - Subconscious Planner: ")" detected = false

Purpose:
Interpret a natural Conscious thought and output one strict Planner action,
including Sleep when the Conscious mind genuinely proposes it. Has a similar router to Module 4 to route the planner tool calls.
Route Purpose, Goal, or Step update to Module 6. These are very basic key editing. Route Sleep into
subconscious memory forgetting Module 7. Or route No_Update into subconscious memory Module 8.

MODULE 6 (3/5 Planner Branches) - Agent State Update Routing

Purpose:
Apply exactly one selected Purpose, Goal, or Step update.

MODULE 7 (1/5 Planner Branches) - LTM Sleep, Recall Reinforcement, and Forgetting

Purpose:
Run only when the Planner selects Sleep. Converts LTM embeddings into a JSON for processing.
Use JSON_Count_keys at the start, once, to compare if the sleep is truely required.
If JSON_Count_keys >= LTM_MAX_ENTRIES apply recall-importance increases to the LTM json, then normalize values.
forget the least-important eligible memories until it's at LTM_MAX_ENTRIES - LTM_MAX_WINDOW, 
Run JSON_Count_keys again and set LTM_ENTRY_COUNT to that number, in VARS. 
rebuild the embedding bundle, clear the applied recall tally after a successful write, 
and produce a sleep-result event.

The core node pattern can be adapted from the LTM maintenance branch in
2-Agent_part-Start_heartbeat_LTMsleep0-01.lean.json:

- Embedding_Bundle_To_JSON
- JSON_Count_keys
- JSON_Tally_Found_Keys in Module 8
- JSON_Mass_Math_Keys
- JSON_Mass_Math
- JSON_Mass_Remove
- Boolean_Output_Switch or equivalent branch nodes
- Embedding in Overwrite mode
- File_Write
- Explicit branch rejoin and sleep-completion trigger

MODULE 8 - Subconscious LTM Query and Retrieval

Purpose:

retrieval.
Generate an embedding query, retrieve approximately three relevant long-term
memories, increment their stable timestamp IDs in LTM_RECALL_TALLY.json, and
pass the recalled memories to the Thinker.

MODULE 9 - Subconscious Thinker

Purpose:
Return strict TEXT or IMAGE output:
route IMAGE to an "Image generation" placeholder that, when there's an image generation workflow attached, will immediately save over `media\current\current.png`, 
OR
route TEXT into AGENT_STATE to become the next QUERY.SUBCONSCIOUS_USER message for LAST_RESPONSES, and QUERY.RESPONSE for LAST_RESPONSES_SUB. The reason why is because, for the Conscious chat history the TEXT is the Subconcious user's QUERY. For the Subconcious chat history, the TEXT is it's response to the Conscious LLM's query. Two separate LLMs talking to each other have to have opposite roles in their chat history. LLM and User, from their own perspective.

MODULE 10 - Immediate Event Merge / Last Responses

Purpose:
Branches converge; body result, state update, Sleep result, or Thinker all funnel into this module.
The Get node for NEW_CONSCIOUS_RESPONSE, the AGENT_STATE IMAGE_DESCRIPTION_OR_PROMPT, OCR and SUBCONSCIOUS_MSG are combined into 2 different entries for LAST_RESPONSES and LAST_RESPONSES_SUB.
Any produced image has already been saved to the constant path. 
Pretty much just a Prompt combine and then json append and file write, (creating the new LAST_RESPONSES entry and also the LAST_RESPONSES_SUB entry and appends and writes both).

MODULE 11 - Emotion and Role

Purpose:
Receive the current LTM count and configured maximum, then generate and save
the Emotion and Role that will shape the next Conscious decision. Memory
pressure may contribute to tiredness without forcing Sleep.


MODULE 12 - STM Summariser

Purpose:
Count Last Responses against LAST_RESPONSES_MAX. If Last Responses is not over capacity, skip STM creation and continue toward cleanup.
If Last Responses is over capacity, convert the oldest Last Response's QUERY.IMAGE_DESCRIPTION_OR_PROMPT and full QUERY.OCR into a combined SCENE_SUMMARY.
Remove the LAST_RESPONSES QUERY.OCR key/value pair from the read copy, edit QUERY.IMAGE_DESCRIPTION_OR_PROMPT into QUERY.SCENE_SUMMARY, and append that compact entry to STM.
Don't overwrite the LAST_RESPONSES or LAST_RESPONSES_SUB here. Just read it and alter the read version to become the STM version.
Same with STM_SUB.

MODULE 13 - LTM Creator and Storage

Purpose:
Count STM against STM_MAX. If STM is not over capacity, skip LTM creation and continue toward cleanup.
If STM is over capacity, evaluate the oldest STM entry and either return "Nothing new" or create one candidate LTM memory.
If a candidate memory is created, use that generated memory as the embedding query against the LTM store, then use a second LLM to decide whether it is significantly different from the query results.
Update the embedding store only when the candidate memory is significantly different and contains something new, and increment VARS LTM_ENTRY_COUNT only after a new memory is written successfully.
Start with Get STM for now. If STM_SUB is required, I'll use that instead. 
Either STM or STM_SUB is accessed, not both. The Conscious LLM never needs its own LTM file since it never directly reads LTM.


MODULE 14 - Cleanup.
This uses JSON_Count_keys to count root keys of the JSONs and if they are over the count, it removes key index 0 (it's how JSON_Remove_Entry works when you don't know the key but you know the rootkey index). It just keeps this simple process out of the more complex modules from earlier, leaving them to do their work. Then this node just does a cleanup of any issues before the next turn.

Remove index 0 from LAST_RESPONSES; and retain no more than 3 (set in vars) entries. 
Remove index 0 from LAST_RESPONSES_SUB; and retain no more than 3 (set in vars) entries. 
Remove index 0 from STM; and retain no more than 10 (set in vars) STM entries. 
Remove index 0 from STM_SUB; and retain no more than 10 (set in vars) STM entries. 


15. MODULE CONSTRUCTION RULES

- Each module must be understandable and testable independently.
- Placeholder start nodes describe the exact upstream value being simulated.
- Placeholder end nodes describe the exact downstream module and purpose.
- Placeholder nodes are removed when modules are joined.
- Lean JSON must preserve node IDs, node types, inputs, dynamic settings,
  outputs, and reciprocal connections. 
- Authored lean JSON files must be UTF-8 without BOM. A UTF-8 BOM causes the
  workflow compiler to fail before reading the JSON.
- Set/Get nodes in authored lean modules must include their visible `var`
  labels so the workflow is readable immediately after import. A separate
  Node ID map may still be kept as a quick reference.
- Do not include custom error-preview wiring in authored module workflows
  unless explicitly requested. Native node error outputs remain available for
  manual inspection during testing.
- Branches must rejoin explicitly when later processing must happen for every
  outcome.
- Every branch must be tested for both its active and inactive condition.
- Strict LLM outputs must pass through JSON_Cleaner before JSON processing.
- File writes that must finish before another module starts must produce an
  explicit downstream trigger.
- Do not set very small LLM output caps just because the expected final answer
  is short. Local models may need room to complete internal thinking before
  returning the concise response.
- The numbered example workflows may be consulted for node patterns only.
  Their agent logic must not be copied into this design.



16. DEFERRED IMPLEMENTATION DETAILS

These do not change the agreed architecture:

- The final image-generation model and nodes.
- Whether QUERY.OCR recieves generated descriptive metadata (OCR from PyAutoGUI node) or if 
  the QUERY.OCR value is set to "Imagined", the workflow still works the same.
- Cosmetic node placement and final Set/Get reference maps.
- Final model choices, temperatures, and token limits.
- Fine tuning of the supported wait(seconds) spelling and validation.
- Prompt wording after module testing reveals actual model behavior.
- Final values for LTM_MAX_ENTRIES, LTM_RECALL_INCREMENT, and
  LTM_FORGET_THRESHOLD etc (fine tuning variables in vars).
  It should work the same if the LTM_MAX_ENTRIES is 10 or 1000.


17. CURRENT AGREEMENT SUMMARY

- Identity is immutable and stored separately.
- Purpose, goal, step, Emotion, and role are stored in AGENT_STATE.json.
- The Planner changes at most one of Purpose, Goal, or Step per cycle.
- The Planner can alternatively select Sleep when the Conscious RESPONSE
  genuinely proposes sleeping or memory maintenance.
- State changes never automatically cascade. (Purpose change doesn't update the Goal or Step.) 
  Confusion is allowed just like how humans get confused, if they change their purpose in life and don't change their goals.
- PyAutoGUI is the agent's body and normal method of using the computer.
- wait(seconds) is a body command that refreshes screenshot and OCR.
- Internal thought (not image generation) does not refresh sensory data.
- No_Update always proceeds through LTM retrieval and the Thinker.
- The Thinker always receives recalled LTM entries when available.
- The Thinker can produce a text SUBCONSCIOUS_MSG or an image-generation request (generated image does overwrite the current image instantly).
- The prototype keeps one physical image at `media\current\current.png`.
- Every active Last Responses entry already contains a description matching
  the current PNG.
- PyAutoGUI or image generation overwrite the PNG immediately; Each will 
  instantly overwrite the IMAGE_DESCRIPTION_OR_PROMPT text and OCR text in AGENT_STATE.
- LAST_RESPONSES are Conscious-side chat turns with RESPONSE and QUERY.
- LAST_RESPONSES_SUB are Subconscious-side chat turns with RESPONSE and QUERY.
- Emotion and Role are not stored in Last Responses or STM; they live in
  AGENT_STATE.json and are added separately to prompts.
- Older Last Responses retain full OCR or image prompts but no historical
  image files.
- There is no mechanical security veto over valid bodily commands.
- Last Responses retains three (variable set in VARS), full chat turns.
- STM retains ten (variable set in VARS), condensed chat turns.
- Older STM (over the capacity) might be converted into a meaningful LTM, but is always discarded from STM.
- Example workflows teach node construction, not agent behavior.
- Memories recalled for the Thinker accumulate pending importance increases.
- Emotion/Role receives LTM count and capacity, so excess memory pressure may
  be experienced as tiredness without forcing behavior.
- LTM forgetting runs only when the Planner selects Sleep. If sleep branch runs under capacity, it doesn't remove anything and the node breaks out of the loop instantly with no changes. But it shouldn't sleep unless it's over capacity and gets a "Tired" emotion.
- Forgetting ajdusts LTM importance values by the recall reinforcement values, normalizes importance, removes the
  least-important eligible memories, and rebuilds the embedding bundle.
- The LTM maintenance branch in the example start workflow is a node-pattern
  reference only; this agent has voluntary Sleep but no heartbeat or automatic
  sleep scheduler.
