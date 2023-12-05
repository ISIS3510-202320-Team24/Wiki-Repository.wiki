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

2. Sign Up view

* Before the micro-optimizations

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/9c8229ac-6d93-4b38-b57f-2a7e455c0987)

* The following code snippets are reducing the performance:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/a23c675b-535a-40b9-bcd8-b1d387d81896)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/ba958602-66ce-4fe6-8201-d1e4f94fdc54)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/b11f186e-1d66-474a-86b1-8f0ad1841fb0)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/3bb74464-65fc-4b0d-bee3-09b2b9c70707)

* The following code snippets are the solutions to the previous ones:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/84711a67-2c51-42f7-a3b3-abcb517db17d)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/7095d9b1-667f-4260-ab35-24d31ce5d5d0)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/74d89992-e090-4772-a8f1-c60e48d2b496)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/f5312da4-fced-48a8-ae1b-805f59e6fbcd)

After the micro-optimization:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/67a1aee5-ba3a-4542-bc9f-44f54a97657d)

Conclusion: There is a clear improvement in the performance of this view.

3. Profile view

* Before the micro-optimization:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/a0c9a6ae-29a6-467d-ba96-1957f6c02527)

* The following code snippets are reducing the performance:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/49503903-a0b9-4a3f-ac49-24177e6493d0)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/e0131417-ae88-427f-9916-9ed95e1e4637)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/2e47c125-9820-49cf-a49e-7135e3d19062)

* The following code snippets are the solutions to the previous ones:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/daa85a5b-8e15-4898-a6da-9577fe59451f)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/6c3f7c00-05fe-4c90-b271-9913bdf55f69)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/783e7126-b1c8-4e99-80b9-4286868fc15d)

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/536b8f08-e5a3-4f06-9a42-f36341f6157f)

After the micro-optimization:

![imagen](https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69648390/ef97232e-1bef-40c2-90c2-559dcd81c919)

Conclusion: There is a clear improvement in the performance of this view.