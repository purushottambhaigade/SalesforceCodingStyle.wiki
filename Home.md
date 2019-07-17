# Contents of the Wiki

- The Mission
- [[Style Guide|Style Guide]]
- [[Code Review Process|Code Review Process]]
- [[Version Control Process|Version Control Process]]

* * *

# The Mission

The responsibility of any member of the engineering team is not only to deliver, but to produce the highest quality code at every stage of the delivery process. Code should not only be checked for quality but also should be checked for quality before even being shown to peers. Quality code is produced when it is agreed upon to be 

1. reliable,
1. lean,
1. readable,
1. and extensible.

## Reliable

Code that is reliable can withstand changes in the environment without causing interference, or even if it cannot, it has systems in place that can quickly indicate that there are issues. A large part of reliability is having quality tests and the discipline of maintaining them. Additionally, [code review](Code Review Process) can increase the reliability of code by allowing other individuals to verify that the code can function in various situations.

## Lean

At times, developing quality code equates to adding the least amount of code possible. Making the minimum possible changes to an environment minimizes the impact of the changes on the rest of the system, allowing fewer opportunities to interfere with other functionality. Included in that mindset is the awareness of knowing when to encapsulate common code when it is being used often. At the same time, it is crucial to avoid over-engineering by prematurely imposing structure that is not needed. Lean also means having the awareness of being and dedication to be more efficient and elegant, in one's own code as much as possible and also when reading the code of others. Always look to improve code by using and discovering standard or preexisting functionality, and learn when it is right to make those changes.

## Readable

Over time, a piece of code will be read by any number of individuals. It is important for the code to be written so that it can be easily understood by anyone looking at it, not just the original owner. Clearly and succinctly indicating the intent of the code allows for fewer errors in judgement and less assumptions to be made. Readable code is properly and consistently formatted, strives to be relevant in naming, and is efficient when possible but explicit when necessary. Agreed upon styles and conventions are collected in the [Style Guide](Style Guide).

## Extensible

Code that can be modified and reused easily- especially by others- indicates that the code is highly extensible. By properly applying correct patterns when appropriate and identifying key portions of functionality that are likely to change over time, codebases tend to be structured in a way that takes the least amount of effort to modify.