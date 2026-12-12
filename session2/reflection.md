\# Practical Activity 2 Reflection



\## 1. How do GitHub Issues and Pull Requests work together to support change control?



GitHub Issues and Pull Requests work together to provide a structured way to manage and track software changes. Issues are used to describe the requested change, its purpose and acceptance criteria, while Pull Requests allow developers to implement the change in a separate branch and submit it for review. Linking a Pull Request to an Issue using a closing keyword such as `Closes #1` creates traceability between the original request and the completed implementation. This process helps ensure that changes are documented, reviewed and properly merged.



\## 2. Why did the merge conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict happened because both `branch-a` and `branch-b` modified the same line in `session2/conflict-demo.md` with different deployment targets. Git could not automatically determine which version should be kept. The conflict was resolved by combining the intended information into the final content, which stated that staging would be used first and production would follow after approval. A team could reduce merge conflicts by communicating regularly, coordinating changes to shared files, keeping branches up to date and merging smaller changes more frequently.



\## 3. What would be lost if developers merged changes directly into the main branch without using Pull Requests?



Merging changes directly into the main branch without Pull Requests would reduce opportunities for code review and feedback from other team members. Potential errors or issues might go unnoticed because changes would not be checked before integration. The team would also lose a structured record of discussions, review comments and approval decisions. As a result, traceability, collaboration and overall software quality could be affected.

