# A More Natural Way to Build Products — Next-Generation AI-Native Software

Author: @v5ria WK

> [中文](./更自然的产品实现方式.md) · English

Let me start with a requirements discussion. It's an illustration, not the record of a particular meeting.

When we used to discuss what a system should do, we usually put it this way: we need some feature. For example, we need seats activated automatically after a purchase succeeds, we need to be able to retry after a failure, we need a progress page.

The way of saying it that fits better has changed. We now say: when the user pays successfully, how the system handles it; when activation is interrupted halfway, how the system handles it; when the result of a step cannot be stated clearly, how the system handles it. A requirement no longer lands first as a feature list. It describes how the system will act when it meets each kind of situation.

This way of speaking is more like a person briefing someone on a matter. What you say to a colleague is often not "please implement three features," but "this situation has come up; handle it this way." This essay is about how, once a requirement is stated this way, the product should be implemented so that it lines up with this way of speaking. I call it a more natural way to build products.

## The old implementation translated situations into a program

When we received a requirement like this, the usual practice was to write a long product requirements document first, split the situations into features, states, and branches, then write a long program that strings the steps together in a fixed order.

The requirement speaks of situations. What gets delivered is a path laid out in advance. Which step follows a successful payment, which step creates the seat, and where a failure jumps are all written in the program. When the flow changes, the document has to change, and the orchestration code has to change too. What is missing in between is an executor that can look at the current situation and decide what to do next.

A program can of course run the flow to the end. The problem is not whether it can run. It is that every time there is one more situation, someone first has to hard-code the steps for that situation. The system itself will not, just because the situation has changed, switch to a different way of continuing.

## After leaving out the hard-coded flow

When we leave out the process of "first write a product requirements document, then write a long program to string it together," it is not that we don't want the requirement, and it is not that we don't want the work finished. What we want, more than that, is for the system to grow on its own and to operate on its own.

Growing on its own means that when a new situation appears, we don't first have to develop another coordination program for it. Operating on its own means that from start to finish, moving forward, waiting, and recovering are done by an executor that stays present in the system, not by a hard-coded sequence, and not by a person clicking through it step by step at the side.

At that point, what sits underneath should be an AI agent runtime, a resident AI. It is not an assistant that appears for one conversation and disappears when that conversation is done. It stays. It knows how far the work has gotten, and it is responsible for going on after an interruption.

## Make the steps into tools, and let the resident AI string them together

The steps still have to be made into reliable tools. Take the path from placing an order to a QR code. Confirm the order, increase the quota, locate the machine, finish the first-time setup, start the unattended run, wait for binding, and take out the QR code. Each step can be called on its own. Make them standard command-line tools. A person and the AI can both use the same set of commands, and the receipt is the same set of results.

These tools are responsible for getting one step right. Whether the payment has arrived, whether the operation would be executed again, and that credentials must not leak: those judgments stay inside the tool. The tool is not responsible for deciding where the whole matter goes next.

What strings the steps together is that resident AI. After the payment succeeds, it calls these tools according to the order and the seat, looks at the receipt, and then decides the next step. On an interruption, a timeout, or an unclear result from some step, it first gets clear on the original task and the actual state, then continues from the step that did not get done. When the result is unclear, it goes and checks, rather than doing the same step again.

A program can also run these tools through in a fixed order. But the normal path should be that the AI does it first, and that when something goes wrong the AI recovers it first. If the AI only watches the progress from the side and explains the exceptions, while the flow is still executed by the program in a fixed order, that is still the old way of implementing it. There is only an explainer added at the side.

Actions a person must complete, such as scanning the code and logging in, are still left to the person. The system goes as far as getting the QR code ready, and stops there.

## Why this is more natural

It is natural because the implementation follows the way the requirement is stated, rather than first translating the requirement into something else.

What the requirement says is "when this situation happens, how the system handles it." If the implementation is a fixed program, someone in the middle has to translate the situation into features, and then translate the features into steps. If the requirement is handed directly to a resident AI, and the AI, in the situation at the time, chooses the tool it should call, that layer of translation is much shorter.

This is also why it can make developing and understanding the requirement faster. When discussing a requirement, you can say directly how to handle it when this situation comes up. You don't have to first sort it into a feature list and orchestration steps. Once the tools for each stage are stable, a new situation is mainly a matter of letting the AI decide the order, the waiting, and the recovery, rather than writing another program that strings the steps together.

It does not get faster on its own. If, while doing the work, you take the orchestration back into the program and leave the AI responsible only for looking, the part of the cost that was saved has not been saved. To judge whether it has been done, look at one concrete thing: after a situation happens, is it the AI that calls these tools and strings the steps together, and after an interruption, can it continue on its own.

## AI-native products and systems

AI-native SaaS, AI-native products, and AI-native apps should all be like this.

The requirement describes how the system handles each kind of situation. Each step is a stable tool. Underneath, there is a resident AI agent runtime. It strings these tools together according to the current situation, and recovers on its own after an interruption. People and the interface can still use the same set of capabilities, but there is no need anymore to hard-code a path in advance for every business flow.

This is not adding an entrance that can chat onto the outside of an old system. The entrance can speak. If what is underneath is still a hard-coded flow, then when the system meets a situation that was not written down, it still has to wait for a person to change the program. Native means that the way of operating is itself carried by this resident AI.

## Where this can go wrong

This way of doing it can also be used wrongly.

First, the tools are made very thin, but the judgments are also handed to the AI, including whether a payment is valid and whether the same operation would be done twice. Those should stay in the tool. The AI is responsible for stringing steps together and for recovery. It is not responsible for changing the rules inside the tool.

Second, "the AI is present" is understood as "the AI is watching." Read-only supervision can explain what happened. It cannot push the work forward, and it cannot recover.

Third, it is assumed that once there is a resident AI, the tools for each stage can be unstable. If a tool's command, its receipt, and the meaning of failure change every time, what the AI strings together is not the same set of steps, and recovery will not line up with the original result.

A more natural way to build products is not doing less engineering. It is putting the engineering in the right place: the steps are made into stable tools, and stringing them together and recovery are handed to the resident AI. Requirements are described as situations, and the system operates by situations too.
