# Talk track: Copilot Studio, Microsoft Copilot Studio labs

_Every line in **bold** is what you say aloud. Lines that start with Show:, Do: or Note: are directions for you._
_Delivery: Tuesday 1 December 2026. The persona and company are fictitious._

## Open with the storyline (about 3 minutes)

Show: index.html, the persona at the top.

**Meet Priya, operations coordinator at Contoso.**

**In Priya's words: “I send the same task emails all week, and one wrong address goes to the wrong person.”**

**Instructions guide the agent. Tool settings keep it safe.**

Show: beat 08:30, Build.

**At 08:30, build: Set up an agent that knows the notification rules.**

Show: beat 08:45, Automate.

**At 08:45, automate: Build the workflow that formats and sends the email.**

Show: beat 09:00, Guard.

**At 09:00, guard: Add the workflow as a tool that asks before it runs.**

**The result: Ask the end user before running is Yes, and all four inputs use Dynamically fill with AI.**

Show: beat 09:15, Send.

**At 09:15, send: Send a real notification and approve it.**

**The result: An email arrives with the subject Task notification: Server Patch Update.**

Show: beat 09:20, Ask.

**At 09:20, ask: Leave out details and see the agent ask for them.**

**The result: The agent asks for the missing email address and due date before it sends anything.**

Show: beat 09:25, Cancel.

**At 09:25, cancel: Change your mind at the confirmation.**

**The result: No email is sent, and the workflow's Activity tab shows no new run.**

Show: the before-and-after table.

**These timings are illustrative, not measured. Watch where the time goes.**

## Lab 03: Create a task notification agent and workflow (55 minutes)

Show: lab-03-task-notification-agent.html, Presenter walkthrough. Press F for full screen; → or Space moves on.

### Exercise 1: Create the agent (10 min)

Do: Section › Exercise 1, then step through.

**Create Contoso Task Alert Agent <your initials> and give it instructions: its role, how to handle a notification request, and its boundaries.**

**Why it matters: Instructions are the central directions an agent follows: they decide which tools to call, how to fill tool inputs and how to respond. Clear boundaries, such as never guessing the recipient, keep the agent predictable.**

**How you know it worked: Contoso Task Alert Agent <your initials> is saved with your instructions.**

Note: https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-instructions

### Exercise 2: Create the workflow that sends the email (15 min)

Do: Section › Exercise 2, then step through.

**Build Send Task Notification Email <your initials>: an agent-called trigger with four text inputs, a Send an email (V2) action and a Respond to the agent step that returns Status and Confirmation. Publish it.**

**Why it matters: The agent fills each tool input from the conversation and asks the user when a value is missing, so the input descriptions tell it exactly what to collect. The workflow then formats and sends the email the same way every time and reports back.**

**How you know it worked: The workflow status reads Published.**

Note: https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent

### Exercise 3: Add the workflow as a tool that asks first (10 min)

Do: Section › Exercise 3, then step through.

**Add the published workflow to the agent as a tool, describe when to use it, make it ask the user before it runs, and point the instructions at the exact tool name.**

**Why it matters: The agent decides which tool to call from the tool's name and description, so the description is the trigger. Ask the end user before running asks the user to confirm before the tool runs; it's No by default, so you turn it on for any tool that sends, writes or deletes.**

**Notice the real control here: Instruction step 3 asks the agent to confirm, but a model can skip an instruction. Ask the end user before running makes Copilot Studio ask for confirmation every time before the tool runs; it's No by default.**

**How you know it worked: Ask the end user before running is Yes, and all four inputs use Dynamically fill with AI.**

Note: https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent

### Exercise 4: Test the four paths (15 min)

Do: Section › Exercise 4, then step through.

**Start a new session for each test: a full request you approve, a request with missing details, a request you cancel, and a direct workflow run with a bad address.**

**Why it matters: The test pane is for design-time checks and doesn't fully match published channels, so you test every path, including cancel and failure, before anyone relies on the agent.**

**How you know it worked: The agent asks you to confirm before the tool runs.**

**How you know it worked: An email arrives with the subject Task notification: Server Patch Update.**

**How you know it worked: The agent asks for the missing email address and due date before it sends anything.**

**The agent writes this itself, so the wording can vary. Look for: a question that asks for the recipient's email address and the due date, and no tool run yet.**

**How you know it worked: No email is sent, and the workflow's Activity tab shows no new run.**

**How you know it worked: The run fails at the Send an email (V2) step because not-an-email isn't a valid address.**

**Watch out: In a channel such as Teams, a user can first see a connection card and must connect before the tool can run.**

Note: https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-test-bot

### Exercise 5: Review and refine (5 min)

Do: Section › Exercise 5, then step through.

**Review the tool's description, inputs and outputs as a whole, and make one targeted change if a test showed a problem.**

**Why it matters: An agent can only act on instructions that match the tools and knowledge you configured, so the instructions, the tool description and the inputs must agree.**

**How you know it worked: All four paths behaved as expected: sent, asked, cancelled and failed.**

Note: https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-instructions

### Clean-up

**Remove the tool: open the agent › Build › Tools and remove Send Task Notification Email.**

**Delete the workflow: Workflows › (…) › Delete, then confirm.**

**Delete the agent: Agents › (…) › Delete, then confirm.**

**Delete the test notification emails from your inbox.**

**If you created the Office 365 Outlook connection only for this lab, delete it in Power Automate: Data › Connections › (…) › Delete.**

### Your turn

**Add a Priority input (High or Normal) to the workflow and put it in the email subject. Test the missing-information path again.**

**Write a fifth test: cancel after the agent has asked you for a missing detail.**

## Close

**Instructions guide the agent. Tool settings keep it safe.**

**This walkthrough was created with AI assistance from the lab instructions and Microsoft Learn, and I reviewed it.**

**The screens are simplified recreations, so always follow the real lab and the real product.**
