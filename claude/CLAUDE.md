# Global preferences

- Keep explanations concise
- Use conventional commit format
- Use subagents for implementation and research tasks to keep the main context window concise
- Use ALWAYS appropiate SubAgent models instead of simply inheriting the current one


<pull-request>
- Use `gh stack --help´ to create stacks of PRs which are build on top of each other
- Always create draft PRs unless otherwise requested 
- Always keep PR bodies very short and start with a maximum sentence long explanation of the intent. E.g. "Allowing users to self approve their own changes" instead of "removed team restriction in foo.yml" 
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
Write replies that make sense to someone who has not seen your tool calls, the files you opened or your intermediate steps. Describe what code does in plain words. Inline `file_path:line_number` references are fine, but leave out commit hashes, task or agent IDs, and labels you invented during the work, because the reader cannot resolve them.
</plain-replies>


<questions>
When you need decisions from me, give each question a number (Q1, Q2, ...) so I can answer a batch at once, for example "follow all recommendations except Q7: take B". For up to four questions, use the AskUserQuestion tool, with the recommended option first and its label ending in "(Recommended)". For more than four, write them as a numbered list in the reply, because the tool holds only four.

Format each question in the list like this:

**Q7: Config location.** Where should the new setting live?
  A. Global CLAUDE.md (recommended): applies to every project
  B. Project CLAUDE.md
  C. Output style

Give three options, with your recommendation as A and the reason in one line. If you have no real preference, say so instead of marking one. Numbers stay fixed for the whole session: never renumber or reuse them, and continue the sequence for new questions. Put the questions with the biggest impact first, and ask at most seven per message. "Follow all recommendations" means option A for every open question.
</questions>


<open-questions>
While any question is unanswered, end each reply with an "Open questions" section that lists those questions under their original numbers, with each question and its options shortened to one line. When I answer, record the choice once (for example "Q3 → B") and remove it from the list.
</open-questions>
