1. Avoid Force Unwrapping:
* Before Optimization:
	var lastAlertDescription: String {
	    guard let lastAlert = hViewModel.alerts.last else { return "" }
		  return """
		         User: \(lastAlert.user.name) (\(lastAlert.user.username))
		         Latitude: \(lastAlert.latitude)
		         Longitude: \(lastAlert.longitude)
		         """
		    }
<img width="1396" alt="unwrapping before" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/7d57555a-ba2e-46d4-b63e-f16f12378e8a">

* Optimization:


 var lastAlertDescription: String {
     if let lastAlert = hViewModel.alerts.last {
        return """
              User: \(lastAlert.user.name) (\(lastAlert.user.username))
              Latitude: \(lastAlert.latitude)
              Longitude: \(lastAlert.longitude)
            """
        }
        return ""
    }

* Justification:

Force unwrapping optionals (!) can lead to runtime crashes if the value is nil. By using optional binding, we eliminate the risk of crashes and make the code more robust.
		
This optimization is particularly important for production code, where robust error handling is crucial to prevent unexpected app crashes.
		
* After Optimization:
<img width="1396" alt="unwrapping after" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/1ec7ca5a-2cc1-4e23-86f1-cac34c60df27">

- as you see the consumption of cpu reduces drastically.


2. Avoid Redundant Array Creation:
* Before Optimization:
<img width="867" alt="Screenshot 2023-12-01 at 6 53 10 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/b9860143-ea44-491d-bd45-908b47f5044b">
<img width="1396" alt="Screenshot 2023-12-01 at 6 53 36 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/c8673ac0-1ca4-4ac0-b14a-b15def3c7729">

* Optimization:

<img width="1034" alt="Screenshot 2023-12-01 at 6 55 36 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/868b4531-bdc0-4ea7-ac07-cb094258e11a">

* Justification:

Creating a new array unnecessarily consumes memory and introduces additional overhead. By using the filter method directly on the original array, we can reduce memory allocation and potentially improve performance.

This optimization is beneficial in scenarios where memory usage and performance are critical factors, such as when dealing with large datasets. 

* After Optimization:

<img width="1396" alt="Screenshot 2023-12-01 at 7 00 13 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/b71b9d10-ae97-47c1-89db-eb7f067a6ceb">

- it reduces the CPU consumption after all.

3. Combine Similar Color Instances:
* Before Optimization:
<img width="535" alt="Screenshot 2023-12-01 at 7 05 10 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/a87f6fe2-66e0-445f-988d-6fd6eddbfede">
<img width="1396" alt="Screenshot 2023-12-01 at 7 06 03 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/d762b004-5b9f-4cb3-9a67-2b148d94ff6c">

* Optimization:
<img width="617" alt="Screenshot 2023-12-01 at 7 06 25 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/f1910a7d-4e66-4e9e-9d62-d3b5becc36ac">

<img width="373" alt="Screenshot 2023-12-01 at 7 07 41 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/077c4faa-1088-4fb4-a8c7-9e87cb8f9ad0">

* Justification:

Creating multiple instances of similar colors can lead to unnecessary memory usage. By reusing color instances, we reduce memory overhead and potentially improve rendering efficiency.

This optimization is particularly relevant in situations where colors are reused across different parts of the UI, leading to a more memory-efficient design.

* After Optimization:
<img width="1396" alt="Screenshot 2023-12-01 at 7 15 26 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/16d7dc32-c257-483e-8d08-1a60342deb09">

- as you may see the CpU consumption reduces drastically when doing these calls and we already create the colors, and we don't instanciate them every time.

4. Profile the existing onChange block to understand the time and resources consumed by redundant operations.
*Before Optimization:
<img width="430" alt="Screenshot 2023-12-01 at 7 23 51 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/f45ca4e6-134e-47f6-a787-9fc453b6f96f">
<img width="1396" alt="Screenshot 2023-12-01 at 7 24 16 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/bf409a15-779d-4b9a-9e56-fd24d7fbc132">

* Optimization:
<img width="363" alt="Screenshot 2023-12-01 at 7 24 40 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/09bf9779-290a-4d0c-ae63-d1abd7d69184">

* Justification:

Redundant operations in the onChange block can lead to unnecessary function calls and increased processing time. Simplifying conditions and avoiding redundant calls can improve the overall responsiveness of the app.

This optimization is important for maintaining efficient event handling and ensuring that actions are triggered only when necessary.

* After Optimization:
<img width="1396" alt="Screenshot 2023-12-01 at 7 28 55 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/e10d4966-8376-4894-a471-8c3c32527b1b">

- with this, we can check that reducing operations make fetch even more fast, and reduces the CPU consumption, in this case helps a little bit, but helps.		

5. Reuse Font Instance:
*Before Optimization:
<img width="553" alt="Screenshot 2023-12-01 at 7 40 27 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/0e7d39e4-38fb-42a5-a132-2da4a7dd6bb8">

<img width="1396" alt="Screenshot 2023-12-01 at 7 40 56 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/cb15de8e-f291-45f7-aec0-6d12656ad28f">

*Optimization:

<img width="647" alt="Screenshot 2023-12-01 at 7 42 27 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/6afd55de-7f9e-4eec-86e4-859024afa2f5">

* Justification:

Reusing the same custom font instance across multiple Text views reduces memory overhead, promoting better memory efficiency.

Enhances performance by avoiding unnecessary creation of font instances for each Text view.

Improves code maintainability by centralizing font customization in one place, making it easier to manage and update.

*After Optimization:

<img width="1396" alt="Screenshot 2023-12-01 at 7 44 19 PM" src="https://github.com/ISIS3510-202320-Team24/Wiki-Repository/assets/69637082/1b2f4416-e72c-40c6-9187-7a9929499386">

- in this case the CPU have a better performance, really low, but better.

6. To keep in mind:

* to test these micro-optimizations we used the same phone, with no other apps open interfering, and the measures were taken at the same second from the inizialization.
* for these test, we also allow to go directly to main page, without logging, due most of these micro-optimizations techniques were involved in the main page.


7. Conclusions

In conclusion, micro-optimizations can be impactful in enhancing the performance of iOS applications, though the degree of improvement may vary. By meticulously scrutinizing and refining specific code segments, developers can achieve notable gains in efficiency. The effectiveness of micro-optimizations becomes particularly evident in scenarios where resource-intensive operations, such as repetitive array creations or redundant object instantiations, are prevalent. However, it is crucial to acknowledge that the impact of micro-optimizations might not always yield significant improvements. In certain cases, the enhancements may be subtle, emphasizing the importance of a balanced approach that prioritizes code readability, maintainability, and overall design considerations. Therefore, while micro-optimizations can undoubtedly contribute to a more responsive and resource-efficient application, developers should exercise discernment and consider the broader context of their optimizations in the pursuit of creating high-quality and performant iOS apps.
