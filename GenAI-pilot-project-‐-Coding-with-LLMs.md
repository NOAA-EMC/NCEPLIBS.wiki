The NCEPLIBS team is a participant in NOAA's GenAI pilot program. Our work aims to explore the use of large language models (LLMs) in code development, for example,
* using Gen AI tools to assist in code review;
* using Gen AI tools to generate drafts of code documentation;
* using Gen AI predictive-completion features;
* using Gen AI to assist with assembling materials for reporting; and
* using Gen AI to assist with writing code.

This page contains examples of applying LLMs toward various aspects of code development, including best practices so far identified and lesson learned.

# Writing code

# Unit test development

LLMs often perform best when working on smaller-scale tasks, particularly in cases where they do not require the full context of the source code. As such, LLMs can be a useful tool for unit test development. We primarily used GitHub Copilot in Visual Studio Code, feeding prompts through the chat/agent to either autonomously develop entire test programs or provide support in brainstorming test cases.


Copilot allows you to select which model it uses. For unit test development, we focused primarily on testing GPT-4o, GPT-5, and Claude Sonnet 4 since they offered reasonable rate limits. However, we did find that this wasn’t too much of a factor while developing unit tests that focused on single functions or simple programs. In addition to testing different models, we tested different prompts varying the scope and specificity of expectations. 
 
## Model-Specific Observations
**Claude Sonnet 4**
* Often overcomplicates things by creating unnecessary wrappers and helper functions.
* Has a tendency to "overachieve" and will attempt to solve problems (real or imaginary) outside of the scope of the prompt. It helps to explicitly request it not do more than what is specifically asked.
* More likely to fabricate expected values rather than derive them from code behavior.
* Performs well when given explicit constraints, including outlining expectations for what it should NOT do.

**GPT-4o**
* Most generous rate limit of the models used.
* Works incredibly fast, but is not very thorough. It frequently misses multiple test cases, including “obvious” ones.
* Can be useful for conversationally brainstorming test cases, but is inconsistent when it comes to identifying specific input values for those test cases.
* More useful for code snippets.

**GPT-5**
* The slowest of the models tested, but by far the most reliable.
* Requires the least amount of corrective guidance. 
* Most likely to follow the intended scope of the task without being told what NOT to do.
* Consistently provided accurate input values, even in cases where the tested functions performed complex calculations or required a lot of context.
* Captured most, if not all, test cases on its own.

## Lessons Learned

LLMs were consistently useful during the “brainstorming” phase of unit test development and performed well when asked to help think through edge cases that might otherwise be overlooked. Depending on the complexity of a calculation and the amount of context required, certain models could provide precise test inputs that would reach every branch of the code, ensuring complete test coverage.

For small, low-complexity test programs, LLMs could generate workable test code with minimal correction, provided expectations were made clear and minimal code context was needed. The chosen model has a major influence on how prescriptive prompts need to be.

Overall, we found LLMs less reliable when asked to develop entire test programs from scratch, especially when testing functions/subroutines that perform complex tasks. Even for stronger models like GPT-5, larger test programs will contain more mistakes and require more corrective guidance. They will occasionally overcomplicate the structure of the test program and provide weak or inconsistent validation logic. LLMs were also unable to generate expected outputs to the desired precision without completely duplicating the original function being tested.

## Reliable Workflow
After exploring multiple approaches, the most effective workflow involved explicitly limiting the LLM’s responsibilities by removing its control over test structure and validation logic.

Rather than asking the LLM to generate an entire test program, we developed a program skeleton. This included defining variables and tolerances, calls to the function or subroutine, validation, and the overall flow of the program. Code sections intended for LLM assistance were clearly marked using comments with TODO markers, which define a specific, small task. The LLM was then prompted to fill in only the TODO sections.

Here is an example of the prompt:
> For this task, you will only be editing the file test_subroutine.f90, a test program for the SUBROUTINE() subroutine. The other attached files are provided for context and should not be edited. For all comments starting with TODO, perform the requested task. Do not modify any comments and do not do more than what is asked. 

A TODO comment may look something like this:

> TODO: Replace the ??? below with code that initializes the input array for the SUBROUTINE() subroutine. The values should be selected such that every branch of the code is reached for at least one point (i,j). For tests that don’t handle edge cases, values should be physically realistic and result in a reasonable, physically realistic output. Label each test case with a comment that briefly summarizes the intent of the test

Benefits of This Approach
* Maintain a consistent test structure and standard for all unit tests.
* Keeps the LLM focused on a narrowly defined task.
* Reduces time spent correcting generated code.
* Scales to both simple and complex tasks.

# Documentation generation
GitHub Copilot was also explored as a tool to accelerate documentation writing, particularly for filling out descriptions in Doxygen annotations.

The most consistent results came from using predictive completion rather than open-ended prompts. When writing documentation incrementally, such as adding or completing Doxygen annotations alongside code, Copilot generally inferred intent correctly from local context. The generated comments were usually accurate and aligned with existing patterns, requiring only minor edits for precision or wording.

Prompting the LLM via chat to document an entire file produced unpredictable results that required correction. Successful prompts were typically tailored specifically to the file, which could require more time than just writing the documentation without LLM assistance. However, once it was discovered how accurate the predictive completion was and how much it sped up the workflow, attempts to improve the chat prompts were quickly abandoned.

File length and repetition sometimes affect reliability. In longer files with repeated function or variable patterns, predictive completion sometimes gets stuck on an inferred pattern. Manual correction is often needed to prevent the LLM from repeating the pattern, even when the repetition was broken in the underlying code.

Minor mistakes are inevitable, which is why using predictive completion is preferred. This allows developers to catch mistakes more effectively and in real time, while still benefiting from speeding up the workflow.

One downside to relying on Copilot’s predictive completion for generating documentation is that the free version has a monthly limit for the number of lines generated.

# Code review with LLMs

Given the proficiency of many established LLMs at working with code, our team has also explored the use of LLMs to assess code modifications and supplement human code reviews (i.e., for GitHub pull requests).

## Via web interfaces

A number of LLMs provide free, web-based interfaces which can be used to generate code reviews. This approach does not lend itself to comprehensive, systematic automated code reviews, but may nonetheless be sufficient for targeted reviews providing suggestions or bug detection for modest pieces of code. Limits on the number of input tokens, especially in free-tier LLM services, present one important limitation on the utility of these approaches for analyzing entire code bases or extensive code changes.

## Via APIs (continuous integration)

There are several providers of free RESTful APIs, each of which has usage limits. As a proof of concept for integrating these with our GitHub Actions-based continuous integration pipelines, we have created the [NOAA-EMC/ci-llm-code-review](https://github.com/NOAA-EMC/ci-llm-code-review) custom GitHub action. This action can be run manually or automatically for a pull request.

We have found the rate limits to be fairly restrictive, and therefore the ci-llm-code-review action generates separate code reviews for each file (i.e., each file is reviewed within a separate query to an LLM API). This necessarily limits the insight that the model has into the code, as it is unable to obtain context from other files to determine, say, whether a given change to a variable's name or data type has been appropriately propagated. Here is the custom action's default prompt:

> Create a code review for the following file diff. Structure the review as 'Summary of Changes,' 'Issues & Possible Errors,' and 'Suggestions' with possible better approaches if appropriate. Focus your review on the new and removed lines indicated by + and - symbols, using the surrounding context to understand the impacts of those changes. These changes are part of the NOAA EMC '${{ github.event.repository.name }}' repository, so please consider the implications of these changes for the rest of the code.

Out of the available free providers, Google Gemini's rate limits are the most generous, with input token limits established on a per-day basis, and we have done some testing of providing many files' worth of context within a single query. The model's ability to navigate the code has proven to still be fairly limited, but this work is only preliminary.

Apart from the challenge of finding free tools with reasonable rate limits, the other main challenge is in developing queries that consistently yield accurate, usable code reviews. Our initial testing produced code reviews that were highly inconsistent in their scope, depth, and accuracy. Whether generating one-off reviews or automated ones, we find it useful to provide explicit instructions as to the scope and depth, and even saying "be thorough and accurate" does not hurt.

### Example: Reviewing NCEPLIBS-basio modifications

Here is a sample review generated by the Microsoft Phi 4 model in a randomly chosen set of changes to the NCEPLIBS-bacio library:

<p align="center"><img width="928" height="860" alt="bacioreview" src="https://github.com/user-attachments/assets/a1ff27bd-41f6-4438-aa87-c3b5aafa1dde" /></p>

The model has correctly parsed the diff-formatted code modifications. As with most LLM-generated reviews, especially given the limited context provided, the insights are often limited and can be a bit generic. For example, the review says, "Ensure that all version updates are consistently documented," and, "Verify that all references to bacio in the codebase are updated to baciol," because it does not have the context that would be needed to directly confirm whether corresponding changes were made.

In our investigations so far, the LLMs tested-- Google Gemini 2.0, MistralAI, GPT 4o, Microsoft Phi 4-- have all proven fairly adept, though not 100% accurate, at parsing diff/patch-formatted output by correctly recognizing '+' and '-' symbols as representing added and subtracted lines, respectively.

## Via code editors/plugins

We have not extensively explored tools integrating LLMs into code editors (VisualStudio plugins, etc.). From preliminary testing, tools such as Windsurf and GitHub Copilot appear to be reasonably adept at understanding code in context, including explaining and reviewing code. Note that free tools of this sort are even more sparse than free LLM APIs. The applicability of these free-tier tools for larger projects is therefore limited.