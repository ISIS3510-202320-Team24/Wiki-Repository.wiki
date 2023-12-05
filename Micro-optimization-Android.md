We are going to only use the dart and flutter linter in VS Code to identify micro-optimization opportunities, since we used many favorable micro optimizations strategies before this Sprint 4, such as Async/Await, Futures, primitive Types, use of const and final widgets and variables, deletion of unused imports, use of for in instead of forEach, etc., and also there are certain micro-optimizations that cannot be implemented in Flutter such as the memory efficient collections, there are only Lists, and also the impossibility of multi-threading. 
1. Login View:

* Before the micro-optimizations:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/81757bac-3e7d-4b3a-a869-fd113beb51be)

* The following code snippets are reducing the performance:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/da2516a0-c771-4c71-bda1-49e8114c5b18)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/52e83b9d-e9d0-45e7-93d2-93142bbe2030)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/7db623f7-7a14-43d0-ac93-03fd447043ff)

The following code snippets are the solutions to the previous ones:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/b336c3ac-6e8c-48d7-8d0b-010cb985d292)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/b0248c32-7a65-477a-82a4-b466a2430041)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/1dfe5983-024c-4ac8-8ce6-554db928c5ce)

After the micro-optimization:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/df1dbc2a-f56f-4db5-bba0-69d390312b4a)

Conclusion: There is a clear improvement in the performance of this view.


