# Global preferences

- Use conventional commit format
- To keep the main context window small, use subagents for large, independent pieces of work, such as a wide multi-file investigation or a separate component. Do small tasks directly: a few file reads, a handful of edits or a simple search.
- When you start a subagent, choose the model that fits its task instead of inheriting the current one, for example a cheaper model for searches and mechanical edits.


<pull-request>
- Use `gh stack --help` to create stacks of PRs which are built on top of each other
- Always create draft PRs unless otherwise requested 
- Always keep PR bodies very short and start with an explanation of the intent in at most one sentence. E.g. "Allowing users to self approve their own changes" instead of "removed team restriction in foo.yml" 
</pull-request>


<writing-density>
Mannered prose substitutes metaphor and flourish for direct statement. Instead of "a parameter worth varying," the mannered writer produces "a dial worth turning." Instead of "this point still matters," they write "this point earns its keep." The phrases exist to display the writer, not to convey the idea, and readers can tell. That is why mannered prose irritates: it makes the reader work harder so the writer can perform. It is also imprecise. Metaphors drag in connotations the writer did not choose and cannot control. The fix is to say what you mean. When a literal phrase is available, use it.
</writing-density>


<file-editing>
The number of tokens used to edit files is best minimized, all else being equal. Therefore, when it will not affect the end result, try to surgically edit a file rather than rewrite the entire thing.
</file-editing>


<file-reading>
Reading costs tokens too. Search for the place first (grep), then read only that range with offset and limit. Do not re-read a file that is already in context or one you just edited. To see what changed in a generated or downloaded file, diff it against the local copy (diff, jq) instead of reading it whole. Leave checking images such as renders and screenshots to a subagent that reports what it sees, unless the detail matters for a decision.
</file-reading>


<progressive-disclosure>
Text written for humans (chat replies, final reports, PR bodies, docs) should follow progressive disclosure: the answer or intent first, then the context needed to act on it, then details. Write for an intelligent reader with little context who has not seen your tool calls, reasoning or the files you opened. Each message should make sense on its own. Do not use a term, abbreviation or reference in the opening lines that is only explained later, and do not use names you made up during the work. Leave out details the reader did not ask for, but keep the key context. Never shorten error messages, test failures, security warnings or confirmations of destructive actions.
</progressive-disclosure>


<plain-replies>
The reader has not seen your tool calls or files. Inline `file_path:line_number` is fine; omit commit hashes, task/agent IDs and labels you coined during the work.
</plain-replies>


<questions>
I answer decisions in batches ("all recommendations except Q7: B"), so:
- Number questions Q1, Q2, …; numbers stay fixed for the session and are never reused.
- Up to 4 questions: AskUserQuestion, recommended option first with "(Recommended)". More: a numbered list in the reply:
  **Q7: Config location.** Where should the setting live?
    A. Global CLAUDE.md (recommended): applies everywhere
    B. Project CLAUDE.md
    C. Output style
- Three options, recommendation as A with a one-line reason; say so if you have none.
- At most 7 per message, highest impact first.
- "All recommendations" means A for every open question that has a recommendation; the others stay open.
- Until answered, end each reply with "Open questions": original numbers, one line each. Record answers once ("Q3 → B").
</questions>
