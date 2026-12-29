# Clean Technical Java & Spring Boot Interview Questions

- **Total clean technical questions:** 1285

1. how do you handle exceptions in one place in a Spring Boot rest API?
2. So, will B run inside a transaction?
3. That is correct because they also work on proxies, async and cacheable annotation, right?
4. So can transactional annotation work on a private method?
5. difference between value annotation and configuration properties annotation and when would you choose configuration properties over the value annotation?
6. Uh so who converts your Java object into JSON in the response?
7. >> Okay and what about microservice design pattern like saga pattern output pattern?
8. How does Spring Boot auto configuration work and
9. Can we use exclude attribute on Spring Boot application annotation or the spring dot auto configure dot exclude property?
10. One is returning the plain object and one is returning the response with the response entity, right?
11. So let's say on a banking project startup fails with an error that a bean with the same name is already defined, right?
12. >> So we are getting no no unique bean annotation, right?
13. Exception, right?
14. So in that scenario we can use it's we are getting no unique bean annotations, right?
15. why do we use transactional annotation?
16. difference between transactional annotation and saga >> Yeah, so transactional annotation mostly we are using monolithic equations
17. And as you said, you were using singleton design pattern as well earlier in the projects, right?
18. what are the ways to implement singleton design patterns
19. can you please tell me what does a thread safe method mean and is synchronized method is same as thread safe method or these two are different things
20. >> If a method is synchronized does that guarantee thread safe?
21. difference between hashmap and concurrent hashmap?
22. can we say we use concurrent hashmap over hashmap due to thread safety and all?
23. So why are not we using synchronized map synchronized map?
24. Uh >> because synchronize map also works for thread safety, right?
25. difference between synchronize if someone is using synchronized map and if someone using a concurrent hashmap?
26. So uh imagine you are building a class in Java for a booking system, right?
27. So my question is why would you use a constructor rather than a regular method to initialize your object with the event date and capacity?
28. what are the responsibilities of that class >> okay if the class has a set if because everything is a object so we
29. why is the constructor name similar to the class name
30. why is it important to override both hash code and equals when creating a custom class?
31. how does hashport improve the performance of collections like hashmap and hasht
32. So should we use a saga pattern here or not?
33. So why didn't you move to the synchronized map?
34. We can use uh the atomic integers and all instead of ver keyword if we are facing some concurrency issues, right?
35. What are the purpose uh what's the purpose of spring boot starters?
36. Uh tell me what strategies do you use in spring boot for handling asynchronous operations?
37. So what happens if the message is lost in the queue in the Kafka?
38. So let's say uh you are working on a spring boot project, right?
39. So, >> Okay, so primary bean annotation Sorry, primary annotation we generally use for when there are two or more beans are qualified, right?
40. So, if we indicate it as a service >> or service annotation, right?
41. what is the default scope of a Spring Bean?
42. Okay, so if a bean is singleton, does that mean it is thread safe?
43. can you tell me the purpose of a Spring Boot starter JPA or any other starter in our Spring Boot project?
44. explain your junior about Spring Boot starters?
45. When A runs, will there be a transaction around B?
46. >> Uh A has transaction annotation or not?
47. How executor services works behind the scene?
48. So at that time >> So we will see no unique bean definition exception, right?
49. can we resolve the circular dependency without using lazy annotation?
50. >> Without using lazy annotation, right?
51. So, we are getting that each response or request is in that particular hash map, right?
52. can you can store it inside a DB also, but the thing is the response is saved in the inside a DB the say it may take us extra space
53. Um since hash map is not a thread safe, right?
54. Um have you worked with cache?
55. To avoid that hitting multiple times, okay, so we'll store the it inside our Redis, okay?
56. explain the contract of equals and hashcode?
57. explain him or her about executor service and like how to configure and how to use that?
58. explain someone who is joined newly, We will firstly start like how executor service comes into the picture like why it is required
59. >> Okay, so how would you handle a situation where multiple threads need to access a shared resource without using the synchronized keyword?
60. Can volatile keyword solves the concurrent issues?
61. If we want to use booleans, we can use volatile keyword but not for numeric, right?
62. can we create a thread in Java without using the executor service?
63. What are the potential issues when directly extending the thread class instead of implementing the runnable interface for high load application?
64. what are the different states of thread in Java we have?
65. Can you describe a situation where a thread remains indefinitely in the waiting state?
66. A thread can remain indefinitely in the waiting state if it is waiting for another thread to perform a particular action, such as releasing lock, right?
67. >> And Have you heard about thread dumps?
68. what is the purpose of the start method in the thread class?
69. So how would you utilize JWT in order to secure the access control?
70. what are the three parts of our JWT and what does each part represent?
71. can you uh tell me a scenario where modifying any part of JWT could lead to a security vulnerability >> yeah it uh if uh the user uh uh user modify the token but uh its signature is changed
72. how does spring security handle this validation process?
73. So have you have you worked with uh spring data JPA?
74. difference between CUR repository and JPA repository?
75. >> CUR repository or the JPA repository?
76. Uh what could be the consequences of using CRUD repository instead of JP repository in a large application with complex database transaction?
77. what are the methods mostly you are using in your projects of a spring data JPA?
78. So how would you approach this using query annotation like what would you do?
79. difference between native query and normal queries?
80. So just asking you a general question in microservice architecture, should we do asynchronous asynchronous communication only?
81. explain the SOLID principles?
82. what is the purpose of polymorphism in our Spring Boot project or any Java project?
83. So, your recent project is based on Java, Spring Boot, right?
84. And what about Spring Boot version?
85. difference between hash map and concurrent hash map?
86. difference between Java 7 and Java Java 8 in the hash map internal working
87. Yeah, that's correct and also in Java 7 as you already told concurrent hash map used segment level locking where each segment had its own lock, right?
88. what is Java memory model and
89. difference between comparable and comparator and when would you use one versus other?
90. So, tell me why can a string concatenation inside a loop cause serious performance and memory issues?
91. >> Uh string concatenation, right?
92. Uh maybe in terms of >> as we know, string is immutable, uh meaning once created, its values cannot be changed, right?
93. And as you already told us, uh we can fix this by lazy annotation as well as constructor injection, right?
94. what is lazy initialization exception error?
95. So in order to fix this we could use a transactional annotation, right?
96. So we have >> not giving at the rate primary and also we are not giving at the rate qualifier annotation then what would happen?
97. >> And what's the default one that Spring Boot uses?
98. Um tell me how would you ensure sensitive data like passwords is not persisted accidentally with JPA?
99. Mark's field like transient annotation, right?
100. Um have you used flush method inside a transaction?
101. explain the Saga pattern and also tell me when you would prefer it over two PC in microservices?
102. So, Saga pattern, as you already told, it's a series of local transactions plus compensating action, right?
103. how does Spring Bean life cycle work internally?
104. can you tell me why does the Spring Boot prefer constructor injection over field injection?
105. And other than null pointer exception, do we have other benefits as well using a constructor injection?
106. Um have you used conditional annotation in Spring Boot?
107. Have you heard about scheduled annotation?
108. Old Java versions and new version?
109. can you tell me a constructor can be final, static, or abstract?
110. can we create a singleton design pattern?
111. And that we can use >> you said constructor is private while creating the singleton design pattern, right?
112. And what happens if a static block throws an an unchecked exception?
113. why is HashMap not thread-safe?
114. how does ConcurrentHashMap handle concurrency differently in Java 8 versus Java 7?
115. So does it remove the element at the index one or the integer value one?
116. can you add a string to a list of object?
117. >> Can I add a string to a list of object?
118. No, it like when we define a list, we already mentioned what type of data which are the list is holding right >> So, we define like integer, string, and we can also define inside list, right?
119. can we insert a string then?
120. Object is a parent class of string or integer or anything, right?
121. So, we are using integer wrapper class?
122. explain enum in Java?
123. Collection of number, right?
124. >> So Ekta, if you had to scale a Spring Boot application to handle high traffic, what strategies would you use?
125. Describe how would you use rest template or web client to consume the rest API in your spring boot application?
126. So, Ekta, since you said you have worked with Spring Data JPA, right?
127. Uh it is specific It is specifies the package where Spring should look for repository interfaces, right?
128. tell me about pagination and how to implement pagination in Spring Data JPA?
129. >> It can be implemented using pageable as a method parameter in repository query methods, right?
130. can you share your strategy for managing branches in a collaborative project using Git?
131. Can you tell me what issues might arise from overusing auto annotation and how
132. how does spring inversion of control IOC container work?
133. difference between application context and bean factory and in what scenario would be factory be preferred over application context?
134. difference between a bin factory and application cont context
135. So uh have you used JPA repositories?
136. what are the different types of spring bean scopes and how are they used in real world scenarios?
137. difference between spring bean and a regular Java object?
138. can we define a spring bin in a configuration file?
139. can you tell me the purpose of bean annotation?
140. can you tell me what problem did lambda expression solve in Java?
141. Can a lambda access local variables?
142. >> Can lambda expresses local variables?
143. What are effective final variables in lambda expression?
144. difference between map and flat map?
145. >> What happens if you use map where flat map is required?
146. What happens if where flat map is required?
147. Can you please tell me what makes an interface a function interface?
148. >> Uh what makes uh function interface only?
149. Which function interface uh fits best?
150. And what if hash code same but equals false?
151. Uh >> uh >> we know tree set does not use hash code right?
152. >> What happens if you change a field used in hash code after putting in hashmap?
153. So tell me why not use hashmap in multi-threading?
154. difference between comparable and comparator?
155. Can an object be created without calling a constructor?
156. difference between double equal and dot equals
157. how do you make a class immutable?
158. >> And uh yeah and uh >> is is string truly immutable?
159. Um what if in a immutable class there is a list field?
160. >> So for that uh >> list is immutable, right?
161. difference between final, finally and finalize?
162. difference between array list and link list and which is better for search operation?
163. difference between array list and link list is uh like for search operation uh we will use array list
164. can you tell me the internal working of hashmap?
165. difference between minor garbage collector and major major garbage collector?
166. can we restart a thread?
167. how do you secure spring uh boot application from the scratch what would you do?
168. How would you create and use a custom spring boot starter?
169. difference between component service and repository annotation and also tell me
170. can we interchange these annotations like using service annotation at repository and repository in the service files
171. how do you manage and switch between spring boot profiles
172. So CRUD is a basic CRUD operations and JPA along with the basic uh CRUD operations we have some JPA specific methods like flush, save, flush, badge, leads, right?
173. >> Custom query for JPA, right?
174. how do we enhance the API?
175. can we create a rest API?
176. Um so is a string truly immutable?
177. Um it is truly immutable and is it thread safe?
178. Uh there's a pair in the hash map, right?
179. can we override only equals and skip hash code?
180. Um and also tell me why does hashmap use hash code first then equals?
181. why do we use synchronized keyword?
182. >> Is also used for synchronization like sorry to make a method or anything thread safe right?
183. difference between normal stream and parallel stream?
184. difference between copy and write array list and synchronize list?
185. When would copy and write array list be a bad choice?
186. Why is volatile not enough to make operations thread safe?
187. So just try to think like what would you do?
188. So, what exactly happens when a spring boot application starts internally?
189. what is that uh uh spring boot application annotation uh like enable auto configuration
190. can you create a singleton with enum?
191. Can concurrent hashmap allow null keys?
192. explain the internal working of concurrent hashmap before and J before and after Javoid like first tell me how it was uh before Jav now tell me how it is after Jav
193. what is CAS uh in concurrent hashmap and where it is used?
194. can you please tell me the internal working of hashmap after Java?
195. So how hashmap decides?
196. explain a string, string builder, string buffer and which one is thread safe?
197. why is a string immutable and what problem will happen if a string is mutable?
198. difference between synchronized and log?
199. can you tell me few methods that lock provide >> okay no like I'm not sure >> okay like try log >> tri lock with lock >> right >> and directly lock unlock Yeah
200. explain volatile with a real world example?
201. So as we know uh string is immutable in Java right?
202. why is a string immutable
203. how does string builder solve performance problem?
204. why do we need string builder?
205. U >> okay is it thread safe?
206. So tell me can a hashmap contains null key?
207. Uh so what does solid mean to you?
208. difference between these thread runnable collable?
209. can you please walk me through the life cycle of uh Spring Bean?
210. difference between hashmap linked hashmap and concurrent hashmap?
211. So what does this thread safe mean?
212. So uh as you said the hashmap is not a thread safe and concurrent hashmap is a thread safe right?
213. can you please tell me how equals and hashboard work together in a collection?
214. Have you heard about synchronized keyword or synchronized blog?
215. can we exclude a specific auto configuration >> like there's the annotation exclude uh for add exclude?
216. what are volatile and synchronized keywords?
217. >> Can volatile keyword replace synchronized keyword in multi-threaded code?
218. what is drag lock and how have you detected or prevented it in your applications anytime?
219. difference between shallow copy and deep copy in Java?
220. explain final, finally and finalize in Java?
221. explain map compute if absent?
222. how does hashmap handle collisions?
223. Have you heard about peak method in a stream?
224. explain transactional annotation and what happens if an exceptions occur inside a transactional method?
225. how do you version rest APIs in spring boot?
226. how does Spring Boot auto configuration pick which beans to load when multiple candidates exist?
227. how does spring boot handle circular dependencies in beans?
228. So have you heard about bean currently in creation exception?
229. explain transactional annotation?
230. >> You mean in hibernate we use transaction annotation?
231. how do you implement pagination and sorting efficiently in JPA for millions of records?
232. So when would you use a native query instead of JPQL?
233. Why not the higher versions of Java like 17, 21, 11?
234. How does concurrent hashmap handle it?
235. Uh so among uh among string string builder string buffer which one would you use in a multi-threaded environment?
236. So string is immutable and string builder and buffer is mutable, right?
237. how does Java handle memory allocation between heap and stack >> memory allocations right?
238. When you create a object of object, the object will be get stored in a heap memories, right?
239. difference between comparator and comparable?
240. how does array list different from link list in terms of performance?
241. Uh so uh if you need to maintain insertion order which set implementation would you choose?
242. why is it important to override both equals and hash code in a class if you are using any collection framework
243. >> Uh suppose you store an object in a hash set, right?
244. difference between concurrent hashmap and synchronized hashmap?
245. So, can two different objects have the same reference in the memory?
246. Which memory will overflow first?
247. Uh >> recursive uh heap and uh heap or stack like uh which memory will overflow first?
248. can you tell me the concept of garbage collection in Java and
249. So, uh since you said garbage collection uh prevents the memory leaks and all of the stuff, right?
250. can we create objects uh in Java?
251. can you create an instance of a generic type parameter?
252. what is spring boot and
253. So, do you write uh REST APIs as well, right?
254. can we add authentication and authorization in the REST APIs?
255. Okay, so moving ahead, have you implemented LRU cache?
256. tell me about linked hash map
257. Also, tell me what issues can arise if a class is immutable but contains a mutable object?
258. And uh uh So, is there any other way also to avoid null pointer exception?
259. What kind of production bug can arise from this in a set-based collection?
260. >> Let's say there is a hash set or there is a set, right?
261. There is a contract between equal and hashcode, right?
262. what are the consequences of using non-final fields in a class used as a key in the hash map?
263. how do you write JUnit test cases?
264. explain the life cycle of a thread?
265. difference between slip method and wait method >> sleep is that the thread sleeps for the thread is in a weight state for some time and then the execution continues
266. how does it different from using lock API?
267. can we call weight outside of a synchronized block and if yes so what will happen or if not then what will happen?
268. uh if we if we call bait outside a synchronized block uh what will happen?
269. So tell me how would you configure and use a custom thread pool executor?
270. So tell me what does a volatile keyword guarantee?
271. Can you tell me uh some new features of Java 17 that you guys are using in this project?
272. So what changes were introduced in Java for hashmap?
273. what are volatile, synchronize and atomic variables in Java?
274. difference between thread runnable and callable?
275. So my question is uh can an immutable object have mutable fields?
276. Uh what happens if you add a mutable object to a hash set and then change it?
277. My question is uh can a functional interface have default or static methods?
278. And what about abstract method?
279. So this is based on completely spring boot right?
280. tell me about spring beans like what spring beans are and
281. Uh have you worked with the spring profiles?
282. Have you connected uh any database to the spring boot application by your own?
283. can we connect MySQL with the Spring Boot?
284. So is there any relationship between singleton design pattern and database connection?
285. And uh have you worked with transactional annotation?
286. So tell me a condition like uh if you are working on transactional annotation right?
287. So how would you handle a scenario where a transaction needs to be rolled back due to an operation on a remote service failing?
288. So, have you heard about compensating transaction or distributed transaction pattern like saga?
289. can we could implement saga pattern here
290. can you tell me the purpose of rest controller and request mapping annotation spring boot
291. explain about spring boots auto configuration mechanism?
292. explain the dependency injection and its types in spring framework?
293. Um uh how would you implement custom scope in spring beans?
294. can you tell me a scenario where you would use bean factory over application context Next uh if the application is very simple like only requires hand in the beans then we can use uh like lean factory
295. explain the concept of repositories in spring data JPA?
296. how do you perform pagination and sorting in spring data?
297. So how would you write a custom query?
298. how does spring data JP handle complex transactions and roll back scenarios?
299. Yeah, as you said, we could use caching and we could also optimize query methods, right?
300. how do you clone a rep repository from GitHub?
301. difference between git rebase and git merge?
302. So what's the latest Java version you are aware of?
303. Have you used sealed classes?
304. difference between an interface and abstract class?
305. So so when should we use interface and when should we use abstract class?
306. can you describe a design decision where choosing between an interface and class significantly impacted the applications architecture?
307. So should I execute from class A or class B?
308. explain the concept of Java collections?
309. Can you please define concurrent hashmap?
310. how do you choose between array list and link list?
311. So what's the difference uh between string string builder and string buffer?
312. So where should we use string buffer over string?
313. difference between equals and double equal?
314. difference between hashmap and tree map?
315. can we create custom exception?
316. How does Java handle memory management?
317. how does Java achieve thread safety in a multi multi-threading environment multi-threaded environment so we
318. can you go for like synchronized uh method or synchronized block we can achieve that thread safety Okay
319. So, how would you handle high CPU usage caused by excessive garbage collection?
320. Have you seen out of memory error?
321. how does Java ensure thread safety in concurrent hashmap?
322. What happens if two threads modify hashmap simultaneously?
323. Uh how would you create singleton class?
324. difference between like you already worked on Spring core project and also uh with spring boot so uh what do you think what's the
325. what is response entity uh response entity is that uh the thing which you want to give the uh to the response for rest API generally we
326. what is mocking you used Mo mock annotation right yes so
327. explain array list versus Link list and
328. can you describe a scenario where ioc might introduce complexities in the application uh sorry
329. how does spring handle circular dependencies and how
330. how do you activate spring uh profile specific spring profile uh uh uh we can write in application
331. can we overload uh this main method uh we can overload but uh yeah jvm will call the Whoever has the string argument so yeah we can over
332. how does spring boot handle dependency management
333. can we use spring batch application which is not using the spring internally um yes we can use that like we have a basic jar
334. can we uh start thread twice
335. can we print something sound conso without main method uh um before Java 1.8 it was possible using a static method but now it's not onwards to Java 8 it's not possible okay okay [Music] so like
336. what are the new features that were introduced in Java that were that that was not pre available previously
337. can you tell uh so as we previously discussed about hashmap right so
338. how do you secure apis yeah like whatever you are implementing the rest services oh yeah yeah rest Services yeah so we
339. what are the methods that we have deed in the rest controller class it rest controller is a combination of controller and response body com okay okay it both and objects as well okay okay so
340. what are the best practices of rest API best practices while writing Rest apis what
341. can we use uh component annotation on our service file uh or database files uh classes instead of service annotation
342. can you override static methods uh in Java
343. can we throw an exception from finally block we have like try catch and finally
344. can you name uh any inbuilt exception
345. can we modify a final object uh reference modify a reference of let's say we have created a final object so
346. can we have annotations to Define uh which will make the spring boot aware that okay these are the classes which we can make the object at run time and we can Auto wire them at the run time okay so
347. How does a hash set make sure it never store duplicates?
348. So is linked hash set different from hash set?
349. And when would you use tree set?
350. But I just I am asking when would you use tree set?
351. Comparable and comparator?
352. So Shiva, tell me what happens if you try to put a null key into the hash map?
353. >> And into the tree [clears throat] map?
354. >> And in concurrent hash map?
355. Tree map with natural ordering throws a null pointer exception, right?
356. >> Priority queue in MySQL?
357. Can we override a static method, and what happens if we try?
358. how does Java decide which one to call?
359. Let's say if I write a parent P is equal to new child, means parent P is capital, parent is a class name, right?
360. what is the order in which static blocks, instance blocks, and constructor run when you create a child object?
361. Would you use an interface or an abstract class here and why?
362. So, do we even need abstract method abstract classes?
363. can we write our Java program without public static void?
364. can we write a Java main program main method without public static void?
365. Uh if you don't declare the method as a static in Java program, the JVM won't be able to launch the application, right?
366. Can JVM execute our overloaded main method?
367. Can JVM call or >> uh execute our overloaded main method?
368. can we declare pointers in Java?
369. Have you have you seen memory leaks in Java ever?
370. Memory leaks >> where and how and why?
371. Uh like >> if if Java is based on auto garbage collections collectors, right?
372. explain the role of try catch and finally block?
373. Uh, is it possible to execute a program without a catch block?
374. Can we write multiple finally blocks in Java?
375. Can you tell me a condition where the finally block will not be executed?
376. Can you tell me any scenarios where using the string pool might not be the beneficial or use cases anything either scenarios or use cases?
377. So what happens when a Java method receives an object reference and changes the object field inside the method?
378. So what changes if the method assigns a completely new object to the parameter?
379. So what happens when a thread holding a lock waits for another lock that is already held by a second thread and also what could be the possible solutions to resolve this?
380. So, how would you decide whether a shared piece of data needs synchronized access or can be safely read without synchronization?
381. Uh so Tanme, could you please tell me what happens when a Java application creates a new thread for every incoming request?
382. What happens if a method which already have a transition and creating a thread inside it
383. can we can use X uh execute service or the so that spring only handles the thread creation or we can move to a different service all together
384. So why can a thread pool be a better choice for a backend application?
385. So tell me when can using parallel stream make a Java application slower instead of faster?
386. So why can creating a large number of threads cause memory problems even when each thread is doing very little work?
387. can we uh investigate the memory leak and uh resolve the memory leaks issue?
388. So what happens if a spring bean throws an exception during its initialization?
389. What happens to the spring transaction is started by the service method
390. What happens when a spring boot finds multiple possible beans for a dependency but no bean has been selected as a default?
391. tell me about these scopes like request, singleton, prototype?
392. We use Java features, Java 8 features in stream, right?
393. So, if someone replace every stream with parallel stream to improve the performance, would you approve it?
394. >> Because in parallel stream, what will happen?
395. >> Not always, but uh >> Then why you would approve it for each and every case replacing the stream with a parallel stream?
396. How how you guys are securing REST APIs?
397. >> Okay, so in order to configure OAuth 2.0 with our back end, what should we do?
398. So, in that case, yeah, so it's not like >> and sealed classes are part of which version of Java?
399. [clears throat] >> They were introduced and you guys are using Java 17 or 21?
400. So, object O you are saying and one is a string S, right?
401. So, in that case the >> If null can be an object, then why cannot we store the null in a string or in object?
402. So, it's a uh capital S string or small string?
403. Can an abstract class have a constructor if it can never be instantiated directly?
404. difference between abstract class and interfaces first then
405. Okay, so may I know the version of a spring boot that you guys are currently working on?
406. So, we have several modules in a spring environment, right?
407. How how would you design a conditional custom validation annotation?
408. Okay, so let's say you are working on a REST API, right?
409. And now you have missed adding a status code in the response of the REST API, right?
410. Uh so, what's returned by default if no HTTP status code is specified?
411. What are the best practices we should know, we should consider while writing REST APIs?
412. Okay, have you worked with API versioning?
413. >> Okay, so when we should use or when we should utilize the API versioning?
414. So, may I know the latest Java versions that you have worked on?
415. May I know the latest features that were introduced in Java 17?
416. explain the working of hash map internally?
417. Um what changes were introduced in Java 8 for hash map?
418. I'm asking about the internal working because internal working were different before Java 8 and different after Java 8, right?
419. tell me about volatile, synchronized, and atomic variables?
420. So, synchronized keyword is that, and for atomic uh atomic I guess it's it's like you uh Atomic variables are also used in multi-threading concept, right?
421. Can volatile alone ensure thread safety?
422. difference between thread, runnable, or callable?
423. So, if someone wants to create a REST API from scratch, so how would you, uh, do that?
424. And uh what would you do in pom.xml in order to write REST APIs?
425. Uh so, like uh Web Starter uh uh we we will add some more uh like uh there's an dependency uh for like um Spring Starter Web uh like Uh REST?
426. can you tell me some uh starter names of a Spring Boot that you have used?
427. May I know the new features that were introduced in Java 17 but not in Java 8 that were not in Java 8?
428. Like normally in the Spring Boot, we have the like Lombok annotation is there, right?
429. can you tell me how auto configuration in a Spring Boot works internally?
430. how does a Spring Boot manage thread pools in async methods?
431. So, tell me what's the purpose of configuration properties annotation and how is it different from value annotation?
432. Uh can a singleton scope bean safely inject a request scope to be?
433. So, Nitesh, let's say you want to implement method level security in a Spring Boot, what annotations and configurations are needed?
434. Uh have you heard about lazy annotation?
435. And is there any connection of lazy annotation with the circular dependencies exception or circular dependencies?
436. And we could use the lazy annotation to resolve the circular dependency exception and issues, right?
437. Moving ahead, have you seen a no such bean definition exception?
438. What's the Java and Spring Boot versions you are using?
439. Uh so Uma, I just want to know about a transactional annotation and what happens if an exception occurs inside a transactional method?
440. Okay, so what happens if an exception occurs inside a transaction method?
441. Uh okay, so like a propagation defines how transaction interact, right?
442. How do you version REST APIs in a Spring Boot?
443. can we secure our REST API?
444. Like we could use API keys, short tokens, JWT tokens, right?
445. Okay, so I just want to know about a token like how how would we handle token expiration in such scenarios in securing REST APIs?
446. Um have you implemented rate limiting in your Spring Boot project?
447. difference between one-to-many and many-to-many annotation?
448. Okay, moving ahead, how would you avoid the N + 1 query problem with the JP?
449. Okay, uh moving ahead, what's a uh paging and sorting in the Spring Data JPA?
450. Compilation >> The class must explicitly override the conflicting method, right?
451. can you tell me can a abstract sorry, can an abstract class have a constructor?
452. >> From the concrete sub class, okay?
453. Because integer is considered an object, right?
454. Can we achieve polymorphism without inheritance in Java?
455. difference between array list and linked list and when would you choose one over another?
456. Iterator dot Like would you use list array list?
457. Would you use linked list?
458. Like what which which collection would you use and how would you use?
459. what are the Java version that you are using?
460. can you tell me some new features that were introduced in Java 8 as well as that were introduced in Java 17?
461. explain the four pillars of OOP as well as you have to describe real world problem that you that you have solved by applying these pillars?
462. difference between an interface and an abstract class?
463. But in inter- interface we have default methods, okay?
464. By implementing multiple interfaces in a class, right?
465. I have used builder >> way to implement singleton design pattern?
466. can we implement singleton design pattern through enum?
467. And how it is thread safe?
468. Which collection would you choose and why?
469. >> Can array list store key value pair?
470. >> Cannot we use linked hash map?
471. can you tell me the internal working of linked hash map?
472. Of linked linked hash map?
473. What will happen if you remove an element from array list while iterating over it using an enhanced for loop?
474. the roof let's say you have a complex object with optional fields, right?
475. How would the builder pattern help here compared to the telescoping constructors?
476. difference between SOAP and REST API?
477. difference between um JPA repository and CRUD repository?
478. How do you achieve logging in Spring Boot?
479. What's the default logging mechanism in Spring Boot?
480. what is a Spring profiles and
481. How do you achieve multiple DB connections in a Spring Boot application?
482. I have recently used JDBC template for the database connection and For example, you want to include um MySQL, you want to include um MongoDB, then how would you achieve that?
483. difference between qualifier and primary annotation?
484. So, these uh What happens if you add primary annotation on the top of two beans?
485. No such bean definition exception, right?
486. Uh so, I have 1 million records in my hash map, right?
487. What happens in a hash map?
488. Uh can hash map cause a memory leak?
489. Would you use parallel stream or sequential stream?
490. I will use parallel stream because uh >> Why?
491. What are the drawbacks of parallel stream?
492. What thread pool does parallel stream use?
493. Which one is faster among list.stream.filter.map.collect or a for loop?
494. Um when would volatile keyword fail?
495. So, volatile keyword usually uh It would it fail?
496. Uh the class must override the method and explicitly calls once using um like interface A.super method, something like that, right?
497. >> One of Can Can an interface have a constructor?
498. >> Interface, it shouldn't have any constructor for >> Can it have instance variables?
499. Which collection would you use?
500. >> And if both reads and writes are frequent, then we should use synchronized list, right?
501. how does HashMap handle collision internally?
502. Okay, so Annap, um can Java have memory leaks despite GC?
503. Um, wouldn't we check like GC log for analyze heap dump?
504. can you tell me some important dependencies if someone want to add some security spring security stuff in to the project?
505. tell me about a piece of Java code you refactored uh because it become hard to maintain
506. how do you design Java APIs so that other developers don't misuse them?
507. how do I design Java APIs?
508. can we create immutable objects?
509. can we uh let's say uh there is a method uh get list and we are returning that list in that get getters
510. can we do um get uh get list dot add put or some these operations?
511. can we do the dot add if you're returning the list?
512. can we can use the super because by super we can call the parent class
513. But if let's suppose we are working on the Java 8 what we can do?
514. why is hashmap not thread safe?
515. Can we use a mutable objects as a hashmap key?
516. So can hashmap have null keys and values?
517. Have you used enum map?
518. Tell me does concurrent hashmap allows null?
519. >> Concurrent hashmap?
520. Why does equals get called less frequently than hash code in a hashmap?
521. Does hashmap maintain insertion order?
522. why is copy on write ar iteration faster than array list?
523. explain >> the saga design pattern?
524. difference between abstraction and interface?
525. difference between hashet and tree set?
526. how does Java's garbage collector work
527. Um what happens if you don't override hash code when overriding equals method?
528. can you please tell me the different ways to create a thread in Java?
529. [sighs] Um, how would you handle high CPU utilization in Java application?
530. what is the purpose of a spring boot starters?
531. Can you uh tell me the name of some important starters if someone is going to write a spring boot application
532. >> E-commerce domain you are using you must be using spring boot right?
533. Um is spring singleton really singleton?
534. Tell me why does spring prefer constructor injection?
535. why is bean annotation inside component risky?
536. It creates a bean, right?
537. >> A sync in spring boot?
538. difference between JVM JRE and JDK?
539. So can JRE execute this program alone?
540. >> So, um is JVM written in Java?
541. Is JVM single threaded?
542. So what's the role of git in the JVM architecture?
543. explain hashmap working internals?
544. Can hashmap insertion order change after put operations?
545. Order of elements in hashmap there is no guarantee of ordering right?
546. what is stream intermediate versus um terminal operation?
547. what is lambda?
548. difference between lambda and anonymous?
549. why do we use singleton pattern and
550. what is singleton pattern?
551. difference between factory design pattern and builder pattern?
552. tell me about solid principles
553. can we have to implement that bird class uh let's say um a pigeon a pigeon can fly
554. what are immutable classes and how
555. Strings are immutable, right?
556. So, let's say we have created uh an immutable class, right?
557. But >> we put a immutable object inside that >> So, what will happen?
558. So is a singleton always created using a private constructor?
559. So, uh have you used any design pattern in your transition?
560. what is singleton design pattern and it set safety issues
561. how does spring make singleton beans thread safe?
562. So, have you heard about scopes like spring singleton scope means one bean instance per application context not per thread?
563. what is a factory method pattern?
564. how does tree map maintain order?
565. >> Okay so which one would you choose for caching most recently used items?
566. difference between optional off and optional dot offable?
567. Can you tell me how would you make a class immutable in Java?
568. So what if a class has a mutable field like list of a string?
569. how does Java handle thread safety in multi-threaded environment?
570. can we can make our classes in the multi-threaded environment using the by Java uses a multi-threaded environment to get these things
571. Uh when would you use concurrent hashmap over collections synynchronized web?
572. why do we use collections or synchronized map?
573. What is a functional interface and give a real world case?
574. How does the stream API improve code readability and performance?
575. Uh what happens if you add a second abstract method to a functional interface?
576. how does a stream API improve code readability and performance
577. Which solid principle is being violated here?
578. how does spring help achieve the open close principle?
579. Can that violate list of substitution pattern?
580. So can a lambda expressions access non-final local variables?
581. Uh what happens if you try to modify local variables inside a lambda?
582. So inside a lambda expression, can a lambda expression throw a checked exception?
583. So have you worked with the stream API?
584. Can you give me a use case of flat map?
585. can you tell me the Java versions and spring boot versions that you guys are using?
586. difference between Java 8 and Java 11?
587. difference between is like the Java 8 was an like kind of revolutionary that where we introduced to the like lambda link extraction stream API
588. can you tell me what will happen if you call system.exist inside a try block
589. >> Will the finally block be executed?
590. can you override a static method in Java?
591. So can a finally block modify the return value of a method?
592. >> Uh can a finally block return the modify value of the method?
593. Can we declare a constructor as final, static or abstract?
594. >> Uh we have not used that but I heard about that we can like we can use >> and what's what's a Java version you guys are using?
595. So can a lambda expression access variables outside its scope?
596. So, have you used flat map?
597. >> So how would flat map help here?
598. So can a functional interface have multiple abstract methods if annotated with functional interface?
599. explain me about optional classes?
600. >> Uh you don't know about option class?
601. what are the default and static variables in Java?
602. Have you heard or have you worked on reduce function on the from the stream API concepts?
603. difference between array list and link list?
604. how does hashmap different from linked hashmap and tree map?
605. So let's say uh if class B extends class A and both have constructors, which constructor is called first when creating an object of B?
606. So it you so it >> sorry sorry it will first call the constructor of a like the parent class >> and is the uh child class right?
607. can we override static methods in Java?
608. So since Java 8 introduced default and static methods in interfaces, right?
609. >> Uh so when should we still prefer abstract classes?
610. can you tell me like what's the best practice while writing REST APIs?
611. explain lambda expression and
612. explain how this keyword th keyword behaves differently inside a lambda versus an anonymous inner class?
613. So so what will happen if you create your own functional interface with two abstract methods?
614. can you tell me what problem does the option class solve in Java 8?
615. why is returning optional from a getter method not recommended means not a good practice?
616. Uh map is it is only uh one to one mapping and uh flat map it is one to many mapping and map uh it is only >> so in which scenarios would you prefer flat map?
617. can you tell me what makes a class immutable?
618. What class makes a immutable?
619. explain the different states in thread life cycle?
620. How would you ensure thread safety without using synchronized?
621. how does volatile ensure visibility?
622. So tell me how uh do atomic classes like atomic integer right uh differ from synchronized blocks in terms of performance and usage?
623. So can a thread acquire multiple locks?
624. Uh so what if the order of acquiring lock is inconsistence across thread?
625. what is printed for that thread
626. difference between interface and abstract class
627. what is a double check the lock?
628. So tell me how is array list different from link list in terms of performance?
629. how does Java handle method overloading and overriding uh during runtime?
630. can you uh describe a situation where using thread local can introduce memory leaks?
631. So, can a static block throw a checked exception?
632. why is it a bad idea to override equals method without overriding hash code in a class used in a hashmap or hash set
633. how does a Java memory model affect visibility and automacity guarantees in multi- threaded environments?
634. can you tell me the uh use case of auto configuration in Spring Boot?
635. what are the concurrency risk in hashmap in multi-threaded environments?
636. Can uh volatile keyword guarantee thread safety?
637. how does Java memory model impact the use of synchronize and volatile?
638. Yeah, it's nothing but how we how JVM manages the multi threading, right?
639. >> And apart from that we can use uh >> okay so Manos tell me we have garbage collection concept in Java right?
640. can we have memory leaks in Java even we have uh garbage collection?
641. So, how would you design a thread pool that adjust size based on the system load >> system load?
642. When would you use premap over hashmap?
643. why is it a bad idea to override equals without overriding hash code in a class used in a hashmap?
644. how does a Java memory model uh affect visibility and auto atomicity guarantees in multi-threaded environments?
645. how does the Java memory model affect visibility and atomicity guarantees in multi-tered environments?
646. can you tell me how is array list different from list in terms of performance?
647. what are the benefits of using generics in Java?
648. how does conditional on missing bean work?
649. what is uh auto configuration like what's the concept of auto configuration in spring boot?
650. So tell me uh why class path is introduced in auto configuration?
651. Um class path >> have you heard about class path?
652. how does spring boot manage thread pools in async methods?
653. difference between equals method and hash code method?
654. So can this cause memory leak or duplicate entries?
655. So which interface would you use here?
656. >> Which interface?
657. So cannot we use comparator in both cases?
658. So what will happen if we do the same thing with copy on write array list?
659. Why not just use collections dossynchronized map?
660. So what will happen if two keys in a hashmap have the same hash code but are not equals?
661. So how is collision handled differently in Java 8?
662. how do you guys secure your rest APIs?
663. what are we as a JSON we are what we are providing and also it has the security mechanism like
664. what are the security mechanism that is being mean the we have to provide a secret also and this is a mix of that mhm uh
665. So, what happens if a thread calls notify without any waiting threads?
666. explain the concept of thread priority and how
667. can you set the thread priority?
668. what are the resources is going to be the means utilized by what thread
669. What what's the role of constructor in object creation?
670. can you instantiate an abset class?
671. So does Java support object slicing?
672. what is the role of constructor in object creation?
673. can you instantiate an abstract class?
674. can you use a class without creating its object?
675. what is an inheritance in Java and
676. difference between is and has a relationships in Java?
677. So can a class be final and abstract at the same time?
678. can we integrate Kafka in our Springoot application?
679. So what Java version you guys are using?
680. Which collection would you use and why?
681. What is the lookup time for hash set?
682. difference between runnable and thread class?
683. what is concurrent hashmap?
684. So have you used synchronized list?
685. So what happens if you insert 33 elements into a hashmap?
686. what are the main implementation of list interface?
687. why is enum set more efficient than a regular hash set for enums?
688. And what's a Java version?
689. what is a singleton pattern and where it is used?
690. what are the main implementations of the list interface?
691. what are the main things okay inside the list we have link list okay arrow list and vectors vectors stacks copy and write ar M correct
692. So how about the builder pattern help here?
693. So um what's the default capacity of an array list?
694. What would you choose between hashmap and hashmap collection synchronized map and concurrent hashmap?
695. I Is the project are the important annotations that we use while creating REST APIs?
696. difference between a REST API and SOAP?
697. what is a bean?
698. difference between the application context and bean factory?
699. what is spring IOC container?
700. difference between JPA repository and CRUD repository?
701. difference between set and list?
702. What is synchronized keyword Manish?
703. What are lambda expressions in Java?
704. So can a lambda expression access and modify local variables from the enclosing scope?
705. difference between throw and throws?
706. Can we write throw without throws in a method signature?
707. What will happen if two interfaces have default methods with the same signature and a class implements both?
708. difference between uh comparable and comparator?
709. what is the database you guys are using?
710. difference between NoSQL and SQL?
711. And what's the Java version you guys are using?
712. can you tell me the working of garbage collector in JVM?
713. Do you do we have some tools uh that analyze these memory leaks and all in spring boot admin?
714. So may I know the life cycle of an object in Java from creation to uh garbage collection?
715. explain in terms of spring boot or like normal uh Java?
716. can you tell me the scenarios where the final keyword significantly impact the design of Java program?
717. what are the some important features introduced in Java 8?
718. And also optional classes, right?
719. So have you used stream APIs?
720. So have you worked with singleton design pattern?
721. Uh to convert live stream right?
722. difference between array list and link list okay so arist uh stored memory uh sorry stored elements of uh of an object right in a continuous memory in a uh in a main memory
723. how does Java achieve runtime polymorphism internally Okay
724. like uh the inst the instantiation of the object, right?
725. what is a volatile keyword in multi- threading?
726. So, have you implemented custom sorting by using comparator?
727. how does spring boots auto configuration internally work?
728. So what's the Java Spring Boot version?
729. What is polymorphism in Java and how
730. Uh so Vinn uh have you used lambda expressions?
731. what are the benefits of using lambda expressions?
732. can you tell me what have you what you have used in lambda expressions?
733. how does synchronized work in Java sorry sir synchronized work in Java
734. how does volatile improve thread safety the volatile so
735. what is volatile and
736. So what happens if you don't close a stream in Java?
737. how do you detect and prevent memory leaks?
738. explain the role of compilable future completable future completable future in a sense like uh like have you worked on async process async operations?
739. Through the spring boot you're talking right?
740. how do you ensure high availability in a distributed Java application?
741. what are the advantages of java being partially object oriented Java being par partially as we know Java is partially object oriented so
742. what are repper classes reer classes I said like integer have integer reper class mhm like double double reer class integer for in double for double yeah
743. can we write multiple finally blocks in Java multiple fin BL yes no we can't yes we cannot uh use multiple finally blocks they are not allowed in try catch finally block
744. what is the exception and the
745. what are the spring boot starter dependen like scen provid so many St dependency like automatically provides all the feature in the after we ex theard application like starter JP stter web we
746. can we can use Java with that we can use the web features with that these are the basic okay okay h
747. can we disable the default web server in Spring boot application like uh want to use Tom we can use like JT or yeah we can how
748. can we create a non web application in Spring yes we can create okay MH it is like feure you want to use we didn't want to okay
749. So how APIs communicate with each other in your microservice environment?
750. Have you heard about REST template?
751. what is this REST template?
752. what is a Feign client?
753. Have you used Feign client?
754. how does Java's memory model work?
755. Like memory management in Java?
756. difference between heap memory and stack memory?
757. And our methods call back stores in stack, right?
758. How does Java garbage collector work?
759. what is uh so have you connected multiple database in Spring boot yeah yeah we have connected M so how would you do that yeah so in string in application
760. what are uh the important an notations and exception uh this this is a important contr okay okay okay so moving ahead
761. difference between MAV and grer okay so MAV we already find we in Maven we Define all the dependencies in form but in gdel we Define uh dependencies build
762. how do you customize the HTTP response structure when an exception occur come again like I didn't get uh
763. what is serialization and
764. can you tell me the JWT uh how many uh parts are available in the JW so in JW have three parts one is the payload authorization and authentication three three things of the uh what's the
765. what is spring boot starter a spring boot starter is provides the like runtime application runtime application minimum minimum to dependency
766. can you tell me uh uh few things about Maven like
767. what is string ioc container and
768. can we will not any okay okay uh how would you implement a Singleton design pattern with double check locking okay
769. can you give me some hint like we will use short or we will not use short I know like we have one method like comparator do aing as a double we will get yes we have one method or you
770. how does Java distinguish between classes that implements mark interface and those that do not
771. what is the super class of all Java classes object object yes object
772. how does the string constant pool optimize the memory usage in Java so uh so
773. what is the meaning of annotations in Spring boot applications Define annotation like
774. what is annotation
775. why do we use this so annotation is a way of telling what your uh the class does
776. how does spring boot make sure uh the communication is secure between microservices
777. how does spring boot make sure right see like
778. what is the what how spring boot helps is like
779. how do you call functions and procedures in SQL uh we have a concept of uh Processor have you used processor annotation no no okay okay yeah it's fine then moving ahead uh
780. how do you connect to a database in a spring boot application
781. explain exception handling in Java and
782. can we can I use service annotation and repository files your voice okay okay so I'm saying uh
783. can we customize JWT tokens yeah we can customize the JWT tokens also the length customizations on jwtb can also do okay okay okay uh
784. what are spring boot starters and
785. can you tell me some ways uh to secure a spring boot application okay so uh there are ways like uh JWT uh and authentication and authorization okay so what the
786. can you give a name of few some exceptions that you have already created so uh there is uh user not found and there is ID not found okay and uh input uh not correct this type of exception so
787. can we improve database interaction uh of in our within our application
788. how do you approach writing unit test for a springboard application uh for unit testing we have used uh J unit and J unit yes okay or any framework with junit yes Mo moo okay
789. can we include class as a key in hashmap uh yes we can use it while defining we can use like hashmap and then within angular brackets we can provide glass for and okay uh
790. what is a different because we are applying security normally using JWT and all but in uh in aop like
791. what is a different like in aop how
792. can we use this Java generics to improve code readability and safety code readability and safety mhm uh I didn't get your question like how to implement it how to write it now how
793. what is a spring boot starter and like uh
794. can we handle immutable objects or what
795. how does the spring boot optimize jpa performance automatically
796. can you repeat uh what you were saying jdk uh is uh what
797. can we for we have to like take carees of solid principles also so first animal will be the parent class after that uh we can uh
798. how do you implement Security in Spring boot application
799. can you uh brief on junit test cases like
800. what are uh junit test cases and
801. what is jvm jvm and
802. how does it work Java virtual machine it is used used to like run the Java program it is a virtual machine so
803. can you describe the spring uh security framework uh uh Spring Security framework first we have to put a dependency in p
804. difference between AR list and Link list uh like uh AR list and Link list uh we can say that the major
805. can you give an example where you have used a hash set and a scenario where a Treet is more appropriate first tell me where
806. can you implement multiple interfaces uh in a single class um we can uh Implement interfaces so we can use multiple interfaces as we do not create interface object so we can use
807. can you tell scenario where would you choose a concurrent collection over a synchronized one no so in high concurrency applications because they offer better scalability and performance okay uh
808. what are the design consideration uh for choosing between abst Class interface
809. what is the default Bean scope in sing Single are Singleton beans thread safe single be not we have to convert it okay okay yes correct
810. what are the spring boot starter dependencies uh starter dependency mean it will help to start the project okay like in a server like
811. what is spring would have given
812. difference between Mock and inject mock annotations Mo means uh uh if I want to create the fake object of this data then we Mo like is
813. how do you test a spring boot application we are using
814. can you programmatically determine which profiles are currently active in a spring boot application uh there are there we may have multiple profiles right yeah so how
815. what is the interface and in Java and
816. explain the concept of class loads class loaders yeah class loaders in class loaders in nothing but main method uh okay I'm asking uh in the context of this jvm okay I will
817. how do you implement multithreading in Java multi by using the serialization serialization uh
818. can you give an example of a final class and its implications final class yeah okay final class okay let's fin class in the like uh single t uh single you are asking single ton uh
819. what are the packages in Java like uh uh packages in the sense
820. how do you create a stored procedure in my SQL okay like how to
821. what are spring boot starters spring boot starter is a main annotation and uh spring boot starter we can write a pawn
822. what are rapper classes uh rapper class nothing but it's a rapper class Us in the collection um collection concept rapper class means or to convert the object into primitive mhm okay
823. why do we use caching in our project uh
824. can you tell me some key dependencies uh in order to create any spring boot application
825. what are the spring boot starters and
826. how do they work spring boot starters yes uh spring boot starters means uh
827. what is exception and uh like what's the
828. how do you create an object in Java first we can create using that uh system uh new keyword and and uh like you can use loing these things right yes okay so uh like
829. what is git yeah git I know yeah
830. what is git and
831. can we print something on Console without the use of main method in Java sorry
832. difference between the set and err list why
833. what is a reflection in Java uh
834. difference between filter and map sorry
835. difference between filter function and map function of stream API yeah so filter uh we will use to filter the uh our strings so whatever the uh strings elements we have we
836. what is Singleton design pattern uh Singleton design pattern is uh in the Singleton design pattern we have only one uh object for the entire application okay only one so the question is that how
837. can we prevent single ton object from cloning if we try to clone the singon object right so it will create another object so this will break the uh design pattern rules of Singleton class so
838. Can you tell me uh two three most important services that AWS provides and we should uh take leverage?
839. Where are they stored in memory exactly?
840. >> [gasps] >> Okay, so Java gives an annotation called functional interface for the function interfaces, right?
841. Is there any case where you cannot replace a lambda with a method reference?
842. Can the child class override it and throw a checked exception like IO exception?
843. Okay, let's say when you submit a task to an executor service, you get back a future, right?
844. If you call get on a future and the task is stuck forever, what will happen to the calling thread and how would you protect it?
845. So as we know, hashmap is not a thread safe and concurrent hashmap is, right?
846. how does concurrent hashmap stay safe and still fast when many threads uses it?
847. And why cannot we just wrap a hashmap with collections.synchronizedMap and use it?
848. So like all the threads which are reading from that hashmap can read all other values instead of that particular bucket, right?
849. And if if try to put value into the bucket, [snorts] then it it will that lock, right?
850. Do it in one atomic step like compare and set loop or update and get that increments only below 100 and then check the return value
851. how does atomic integers stay thread safe without using a lock?
852. So it was a third party API where we used to >> So how you guys are using executor services?
853. explain the contract of equals and hash code?
854. >> Okay when does a hash set decide of which bucket to use?
855. Okay can a class with a list field still be immutable?
856. >> Okay but let's say we have added a list any list cannot we do something so that we are not returning original list?
857. >> So so why cannot we add a normal list?
858. what is inside the class?
859. What is inside the list?
860. Let's say if you don't pass an executor, which threads run that work?
861. >> Let's say I am not going to use executor, right?
862. As you said you are working on rest APIs a lot, right?
863. So may I know the toughest API you have ever built in your career or in your recent project?
864. Let's say you create a string using the new keyword, right?
865. Let's say you make a class final, all fields private and final, right?
866. Is it immutable now?
867. What if the fields are like list or date those are private and final but that is list or a date so is it still immutable?
868. Let's say we I am getting the list let's say class name is a a dot get and after that I can modify a dot get dot add something like that right?
869. can you tell me the internal working of hash map in detail?
870. >> [clears throat] >> Cannot be used comparator implementation?
871. >> In like in stream only we can use the comparator but you are talking about like different method like separate method we can write for comparator right?
872. Okay, what happens behind the scene when you run a Spring Boot application?
873. Let's say your Spring Boot application starts very slowly due to heavy bean initialization, right?
874. So, I'll all the places like I'll check uh because it will like take too much I like we have IOC container, okay?
875. how does the Spring Boot auto-configuration work?
876. How would you implement validation for incoming REST requests?
877. So, have you worked on collection framework?
878. difference between hash map, linked hash map, and concurrent hash map?
879. It is also useful for multi-threading, but it will like lock the entire map, right?
880. explain how equals method and hash code method work together in a collection?
881. So, hash map having uh like hash map like under under the hood how hash map works, uh we have an array of buckets, okay?
882. So my job is just to create the back end APIs and uh uh just use the like aggregation and all wherever like >> so back end rest APIs right?
883. So what does spring do by default?
884. difference between controller advice and rest controller advice annotation?
885. So, what about an exception thrown from a filter?
886. Does your advice catch that one?
887. Which spring boot version you guys are using right now?
888. And and have you used both valid annotation and validated annotation in your REST APIs?
889. How would you make sure that your new API is not breaking?
890. Um have you used JSON ignore annotation anywhere?
891. So, how would you set this up in your Spring Boot?
892. Uh how would you keep the database password out of your Git repository?
893. >> Password out of Git repository?
894. >> So we have >> Okay, what if uh both classes uh don't have the primary annotation or qualifier?
895. what is happening the same class name and means same beans are not created
896. difference between primary and qualifier annotation?
897. And also we can create a custom user not found exception and handle it using exception handler, right?
898. Then we would return HTTP 404 with a clean message such as user not found, right?
899. can you tell me when when would you use path variable annotation and when would you use request param annotation?
900. how does a spring choose when more than one mapping matches?
901. >> Path, HTTP method, request parameters, right?
902. So, how would you redesign your get API?
903. Now I am asking what kind of data should you never keep inside such a bean?
904. Um but uh what if there is a read only three threads only reading hashmap?
905. uh other tasks generally continue running because they are handled by other worker threads in a thread pool, right?
906. My question is why and what when does a stream become faster?
907. A service uses more memory every day until it restarts itself, right?
908. how do you uh try this?
909. how do you try this >> uh uh sir I would suspect a memory leak I check APU GC activity and hip dump to identify which object are continuously retain
910. Can we use volatile keyword here?
911. >> What does volatile mean?
912. >> So volatile won't work here, right?
913. Does the transaction still roll back?
914. How do you make sure spring roll back when a checked exception is thrown?
915. Suppose when an order is placed, you also need to send notification, update a search index and write an audit entry, right?
916. >> So what design pattern would you use?
917. can you please tell me uh how should we secure a rest API on the basis of authentication and on the basis of authorization what should we do?
918. But there will be a uh flow of errors, server error and a lot of error because database is down, right?
919. How would you implement equals and hash code method uh manually?
920. So, like there is a contract if A uh equals B, right?
921. If A.equals B, then hash code their hash code must be equal, right?
922. explain how Spring Boot auto-configuration mechanism work internally?
923. So, for example, you have uh uh added any bean or configuration or anything or you have added any dependency, right?
924. We can make the API it potent right?
925. Your API takes a request with 15 fields, right?
926. difference between configuration annotation bean annotation?
927. Have you used Saga pattern?
928. So, would you use Saga pattern here or not?
929. So, there are two types of Saga pattern here, right?
930. >> So, what what's the role of Saga pattern here?
931. So, now what Saga pattern will do is it will reverse payment, it will reverse the inventory deduction, okay?
932. Do you really think we should we must use here Saga pattern?
933. That is also annotated with transactional annotation requires new, okay?
934. So, as we have the transactional at the class level and at the method level also you are asking, right?
935. Are we using any heavy SQL queries?
936. Cannot we uh uh we might have using N + 1 query, right?
937. So, it is based on a Spring Boot?
938. So, my question is how a REST endpoint you have created a REST endpoint, right?
939. And also uh we should test these things with cache evicted or cache manager, right?
940. how do you configure this in a Spring Security with a Spring Boot?
941. can we secure our REST API after creating it after working on REST APIs?
942. explain about JWT?
943. difference between heap and stack memory in Java?
944. why do we need it in Java programming?
945. difference between serial garbage collector and parallel garbage collector?
946. Uh in your career, have you encountered out of memory error?
947. Or is stack overflow error?
948. can you please tell me how familiar you are with caching?
949. So, what's the use case of caching?
950. And tell me some important annotations in the Spring Boot that we could utilize to implement the caching mechanism, right?
951. And also tell me if two threads simultaneously call put on different keys, then what would happen in hash map as well as in concurrent hash map?
952. explain what will happen if you override equals method but not the hash code?
953. And what about reverse if hash code are not same but equals returns true?
954. What is the worst-case time complexity in hash map if all keys have the same hash code?
955. Uh If you if your comparator returns zero for two equal objects, are they removed from a tree set?
956. Tree set Tree set uses comparator, right?
957. If If comparator.compare returns zero, it means these are equals, right?
958. Have you used atomic integer?
959. >> Okay, so Ankit, since you said you have worked on Java 8, Java 17 in your projects and maybe more latest versions, right?
960. Okay, so have you migrated from Java 8 to the latest versions?
961. what are the new Java 17 features that you use day-to-day in your task that is not there in the lower versions?
962. how does Spring auto configuration mechanism work?
963. what are all it annotation it has been provided
964. Okay, so Ankit, let's say if you were to scale an application for high traffic, what Spring Boot features would you use?
965. Uh for example, uh we could use um in Spring Boot async annotations, right?
966. explain the process and significance of the spring bean life cycle?
967. >> Um so Ankit, imagine you are developing a Spring Boot application that handles sensitive customer data, right?
968. difference between transactional annotation on a public and a private method?
969. But if yes, but if you if you specifically ask Yeah, but if I put transaction annotation on private method, what will happen?
970. Uh, so if you put transaction annotation on a private method transaction annotation on private method >> work or not?
971. how does Spring Security's filter chain work?
972. Uh, Spring Security filter chain in terms of like what?
973. Um, have you used a filter security filters in your spring boot application?
974. >> how JWT works?
975. how does Spring auto configuration work?
976. how does Spring decide which beans to create internally?
977. explain the Spring Bean life cycle from instantiation to destruction?
978. It is as good as an interface We have one interface called command line run, right?
979. So can a thread go from waiting directly to running?
980. difference between synchronize and lock APIs?
981. difference between hashmap synchronize map and concurrent hashmap?
982. So what if I want to make a hashmap uh thread safe?
983. can you please tell me uh your spring boot application works locally but fails on the server
984. how does the spring boot decide with which application ML to load?
985. uh have you seen no unique bean definition exception?
986. >> What about enam uh singleton design pattern?
987. what are the API calls that are happening in between
988. Uh would you see the GTC pauses memory spikes thread pool and connections >> SQL queries?
989. can you tell me how hashmap resize works internally in Java 8
990. explain the life cycle of a Java thread?
991. difference between tree map and hashmap?
992. Uh have you used parallel stream?
993. difference between factory and strategy pattern?
994. can we create singleton pattern?
995. So cannot we manipulate private constructor by using reflection or serialization?
996. Uh if I want to know the code level things like what would you do related to around to Java concurrency?
997. So is hashmap thread safe?
998. can you please uh tell me uh real world use of any design pattern that you have implemented?
999. explain a real world use of any design pattern that you have implemented
1000. So saga pattern is also very useful in microser architecture right?
1001. >> The failure handling I believe I will use resilience 4j uh the circuit breaker design pattern and >> okay okay so how would how would you design bulk data processing efficiently?
1002. difference between the synchronized keyword and the log interface?
1003. can you tell me how uh Java handle memory management and garbage collection?
1004. So which functional interface you could use?
1005. >> So in that way we can do >> we can use >> and what about comparator and comparable?
1006. how does it differ from Java 7
1007. how does Java ensure visibility of shared data in multi- threading without using synchronize
1008. So have you heard about volatile keyword?
1009. explain what happens when you create a new object in Java?
1010. difference between final effectively final and immutable?
1011. explain the use of thread local?
1012. how does a spring resolve circular dependencies at runtime with proxies?
1013. difference between mock bean and mock annotation?
1014. So what happens if you define a bean in a multiple configuration files with the same name?
1015. can you uh repeat your question like if we if if I want to sort primitive data types versus objects by using array
1016. can you tell me some methods to improve API performance API uh rest API you saying yeah yeah rest API what the
1017. difference between Class loader and class
1018. how does spring boot Auto configuration mechanism work or
1019. can you tell me uh what algorithm AVM uses for G garbage collection internally yeah I hear like uh they use Marx algorithm and also like marks compact Marx compact yeah okay okay
1020. what are immutable classes uh utable classes are stream runtime yeah runtime is also immutable okay yeah single turn also yes okay like yeah yeah how
1021. can we print something on Console without main method in Java um previously it has happened like before 1.7 we can print now also we can print like but we have we need a method very good
1022. can we include a class as a as a key in hashmap uh we can include a class as a key but uh in this case like we have to also override the our has code and equals method then we can include okay correct
1023. can you tell me the time complexities of hash set and hashmap in terms of insertion deletion and retrial okay so like tell or
1024. how do you choose the appropriate design pattern for a particular problem
1025. what is thread and how
1026. can we start thread twice uh no we can't start and if we try to start then they will uh throw like illegal thre state state exception yeah yeah what's the
1027. can we create immutable class we
1028. can we create a server in Java application without creating spring or any other framework without the question
1029. can you disable specific autoc configuration class in Spring [Music] boot uh let's say if I if we need some class to be disabled for auto configuration so how
1030. can we add caching uh things yeah like uh like by using at theate C cable Inn notation by cash cach put like I know the basic things but not majorly used and what uh
1031. can we have implemented the in the new way that is giving the synchronized method for the particular block of code, not the whole method
1032. So in that way the synchronizing the code is helpful and the hash and since the hash map is not synchronized, so when you >> But we can make hash map synchronized, don't you?
1033. But why don't we use that collections.synchronized map?
1034. what is uh required to the uh user and it will go it will go across multiple authorization and authentication also by making use of JSON JWT token
1035. Okay, let's say a create customer API has valid annotation on the request body, right?
1036. >> Kafka, how are we discussing about some asynchronous communication here or like what's the issue?
1037. >> But retry mechanism is different from Kafka and Apache, right?
1038. So um if third party API is not responding, so cannot we think like that why are we waiting if they are not responding?
1039. So is error the same as exception?
1040. why do we still need abstract classes?
1041. >> Okay okay okay so you are saying you are saying in abstract classes we can have methods that have implementations right but interface we don't have is it?
1042. can you tell me what does final mean on a method and on a class?
1043. It doesn't make the object itself unchangeable, right?
1044. >> What will happen if the child class of the same static method?
1045. It we cannot override but the reason is not like it doesn't belong to the class, right?
1046. >> My can >> first tell me can truck extends engine class?
1047. What are the ways to create a thread in Java?
1048. And what happens if you call start method twice on the same thread?
1049. difference between synchronized method and synchronized block?
1050. If a static method is is synchronized, right?
1051. >> Okay, that's a different lock from the instance lock, right?
1052. >> Can the same thread enter a synchronized block it already holds the lock for?
1053. So where would volatile be the right choice?
1054. Let's say you your API is calling three external API or services, right?
1055. Let's say there are three external APIs A B C and your main API is calling first A then B then C, right?
1056. May I know the names of few rest APIs that you have created from the scratch?
1057. what are the specific annotations for rest APIs?
1058. tell me about JDK, JRE, and JVM and
1059. Why is Java called platform independent but the JVM is not?
1060. There are four pillars of OOP, right?
1061. difference between an abstract class and interface?
1062. >> Yeah, interface still cannot hold instance state or constructor, right?
1063. can you tell me why doesn't Java support multiple inheritances, multiple inheritance with classes?
1064. Which Java version you guys are using?
1065. Can you give me any use case of record class?
1066. And uh in that project uh people are using Java 8, right?
1067. And now you are asked to migrate from Java 8 to 17, right?
1068. Why does hash set even care about hash code?
1069. can you tell me what happens if you use a mutable object?
1070. >> How concurrent hashmap works internally?
1071. can we override a private or static method in Java?
1072. What happens when an object has no references?
1073. Can volatile keyword solve every concurrency problem?
1074. >> Uh no, I >> uh have you heard about heap dumps and all?
1075. what are the different ways to implement singleton design pattern?
1076. difference between a bean Java bean and a normal object class?
1077. How does a spring boot handle depend dependency injection?
1078. can you tell me how would you expose and secure a rest API in spring?
1079. Um how would you optimize a slow spring boot application?
1080. So tell me uh in Java can a class be declared as private?
1081. Uh don't we have public class, private class and default classes in Java?
1082. So >> yeah, >> we cannot uh make a top level class be private, >> right?
1083. >> Yeah, only nested inner class can be private, right?
1084. can you please tell me the real use case of object- oriented programming language?
1085. >> Can a class inherit from two classes?
1086. So, can an abstract class have a constructor?
1087. So you don't >> okay so are interfaces and abstracts same >> interfaces and abstract?
1088. So why the same thing applies in the abstract class?
1089. >> If we are implementing any method in the class itself, right?
1090. Can we replace uh traditional for loops with stream API in every case?
1091. Would you replace hashmap with some other collection or would you make hashmap thread safe?
1092. Uh, is runnable a function interface?
1093. So how can a functional interface help here?
1094. So, when would you choose transactional annotation and when would you choose Saga pattern?
1095. Have you used cacheable annotation or anything related to cache?
1096. Okay, so what happens if you call a cacheable annotated method from another method in the same class?
1097. >> Don't you think cache may be bypassed or something else?
1098. So why can a change to a JPA entity get saved to the database even though we never called saved operation?
1099. can you tell me what problems can instance fields cause in a Spring Bean that uses the default singleton scope?
1100. can you tell me why would you use a Spring application events instead of calling another service class directly?
1101. >> Yeah, I was just asking like why would you use a spring spring application events instead of calling another service class directly?
1102. So, like which HTTP client do you use to call other services from a spring boot and which settings do you always set on it or your preferences?
1103. what are the challenges that you guys faced while migrating to spring boot version three?
1104. what are the Java compatible version with Spring Boot 3?
1105. So, what happens if a method marked with a schedule annotation takes longer to run than its scheduled interval?
1106. So, like what does it mean for an API to be item potent?
1107. can we not use a single database transactions across two services?
1108. Why do we use sealed classes?
1109. difference between auto qualifier and resource annotation in spring
1110. Uh you have used primary annotation, right?
1111. And we can also use a qualifier annotation, right?
1112. And what saga pattern does?
1113. So you are saying the purpose is same for both transactional annotation and the saga pattern is it?
1114. Right now what architectural decision would you make to choose uh the NoSQL or SQL database or what would your strategy?
1115. can We use a same database for each services
1116. >> Uh means we if we if we have any synchronization issues, then we use a thread safe uh things, right?
1117. So, how would be choice between string string builder and string buffer?
1118. But, yes, if a thread safety is concerned, then obviously uh, we have to use a string buffer, right?
1119. why is a string immutable in Java?
1120. Can you name some of the predefined immutable classes in Java?
1121. Okay, so what security risk might arise if a string were not immutable, especially in multi-threaded environment?
1122. how does the equal method in a string work, and how it is different from the double equal operator?
1123. So, let's say in a user authentication module, comparing user inputted credentials against uh stored credentials, uh sometimes uses equals method, right?
1124. What issues could arise if we use double equal instead of the equals method?
1125. What's the important features that Spring Boot AI provides?
1126. We can create the AI agent AI agents using features it provides like tools and uh like >> okay so what dependencies we should add while using spring boot AI in our project?
1127. can we can add spring AI along with the LLM that we use like open AI, Gemini like that we can use the model that we want
1128. difference between this open AI uh sorry LLM and this spring boot AI?
1129. And what's the Java version and spring boot version you guys are using?
1130. of which one would you choose among these string string builder and string buffer?
1131. difference between string string builder and string buffer?
1132. So tell me in the try and finally block what happens if both blocks have written statements which one executes?
1133. Yeah, finally block return statement get executed as finally block is the last block that is get >> so catch block return statement will not be executed is it?
1134. difference between an abstract and in interfaces before Java and after Java interface and abstract class?
1135. Why like why default private and these static methods were introduced in after Java?
1136. >> [snorts] >> So, we we have like n number of threads might be accessing the single turn object, okay?
1137. So, whenever it is volatile, right?
1138. If it is not synchronized, right?
1139. Multiple threads like if it is thing if it is not synchronized, object is not Okay?
1140. So, uh have you heard about thread local?
1141. Like what's the purpose of thread local?
1142. So, whatever the data whatever For example, we have a one method which is running by any thread, okay?
1143. It won't be in the like main memory, okay?
1144. Okay, so the equation will not happen on >> So, how would you fix this without moving the method to a different class?
1145. >> Okay, cannot be route through the spring proxy by injecting the bean into itself?
1146. can we create a non-web application in Spring Boot?
1147. Have you used async annotation?
1148. So have you used spring boot actuators?
1149. >> Like you are saying making the class final and making all fields uh final and private, right?
1150. how do you ensure the list cannot be mutated from outside the class?
1151. But, there might have one situation like if we make our list private and final, then we cannot change the list, but we cannot add the values, remove the values outside the class, right?
1152. >> So, then how this class will be immutable?
1153. can you please tell me some new Java 8 features that were introduced at that time and are really helpful?
1154. difference between anonymous class and lambda expressions?
1155. Uh why stream API were introduced in Java 8?
1156. Then why uh stream API came into the picture?
1157. Like if we are if we were writing 100 lines of code, we can do through stream API by 20 line 25 lines, right?
1158. And also if there are we have a big task means millions of loops and millions of iterations then we could use parallel stream, right?
1159. What is happening means Yeah, API could be down for >> What could be the problem and what could be the issue?
1160. >> have you heard about async thread pool?
1161. >> Async thread pool?
1162. >> Yeah, we are using like lists and uh >> array list, linked list or which list?
1163. difference between linked list and array list and their use cases?
1164. what are the advantages and disadvantages of using Java for enterprise level development?
1165. Why Java is partially object-oriented programming language?
1166. Can you tell me what happens when we start Spring Boot application internally?
1167. And what role does a Spring Boot application.run play here?
1168. So in our main Spring >> again?
1169. >> Uh I'm asking what role does a Spring Boot application.run play?
1170. We add this in our main Spring Boot class, right?
1171. explain how auto configuration works internally in Spring Boot?
1172. Is this a microservice?
1173. explain the real things you have built on the top of a spring security and how should someone leverage the spring security
1174. Other than serialization, what would be the differences between their responses?
1175. So, as you said, you are applying some security, so is it a part of a Spring Security?
1176. how does a Spring Boot decide which one to load?
1177. So, at the rate uh Spring Boot application at the rate Spring Boot application have combination of three, right?
1178. And also it is scans all the spring.factories files on the class path, right?
1179. How would you debug a scenario where transactional annotation is not rolling back even after an exception?
1180. So how would you handle memory and performance efficiently here?
1181. How would we handle memory and performance efficiently here?
1182. And the third microservice will notify the customer that some message has been arrived, okay?
1183. >> And how would you handle message ordering guarantees in Kafka?
1184. When would you choose a NoSQL database over a relational one?
1185. So, at that case if there is a pessimistic lock, okay?
1186. >> So, that's a different kind of >> I'll give >> Okay, so, uh, how how would you approach database sharding?
1187. Have you worked on this, database sharding?
1188. what is database sharding
1189. How would you prevent common vulnerabilities in a rest API?
1190. So how how would you optimize JVM startup time?
1191. what is the main use of this uh object pooling is like uh it will improve the uh performance by creating the overhead object creation and then uh garbage collection
1192. explain JVM architecture like the role of class loader runtime data areas and execution engine
1193. Uh and uh we have uh >> what's the difference program and heap memory?
1194. difference between >> stack memory and heap memory?
1195. explain the Java's thread life cycle and also uh the
1196. What happens in this case is like threats can operate on different parts of the map simultaneously
1197. explain Java memory model and how it works?
1198. difference between hashmap concurrent hashmap and collections dots synchronize map promote?
1199. So how would you design a thread safe caching mechanism?
1200. can you tell me the uses of volatile synchronize and rain trend lock?
1201. how does a spring boot auto configuration work uh internally?
1202. What is a design pattern and why are they very very important with respect to our projects?
1203. explain singleton pattern and how
1204. can we implement it yeah uh so singleton design pattern is Like when it's required only one we want to create only one object and utilize in your whole application
1205. explain uh builder pattern, prototype pattern and adapter pattern?
1206. how do you configure JWT based authentication in a spring boot?
1207. And what about securing rest APIs?
1208. can we implement API versioning promote?
1209. Can you tell me the role of classes and objects in a Spring Boot projects?
1210. Um like that common common uh exception, right?
1211. how do you configure a Spring Boot project?
1212. can you please uh mention few advantages of a Spring Boot application?
1213. So are there advantages or limitations of using a Spring Boot that you have encountered?
1214. That first advantage advantage I'm saying uh is there any disadvantages of using Spring Boot that you have encountered?
1215. what are some important annotations in a Spring Boot?
1216. can you tell me the difference uh between controller and rest controller annotation?
1217. So, when would you choose controller over rest controller annotation?
1218. Uh have you worked with the Spring Boot Actuators?
1219. So let's say if you were to scale an application for high traffic what spring boot features would you use?
1220. And what other multiple instances we can use database clustering, right?
1221. how does spring boot simplify dependency injection?
1222. What testing strategies do you recommend for Spring Boot applications?
1223. how do you integrate a non-reational database like MongoDB with a spring boot application?
1224. M uh have you worked with caching?
1225. can you describe a scenario where we can implement asynchronous messaging in a spring boot application?
1226. So what do you mean by inheritance in Java?
1227. can we not override the static method in Java?
1228. So, there will be error like class not found exception, no class definition found, okay?
1229. So, does using volatile make a class thread safe?
1230. difference between string buffer and string builder?
1231. So, in a single threaded environment uh is there any performance downside to using string buffer over string builder?
1232. So your day-to-day task is uh creating request API fixing bugs, troubleshooting, right?
1233. Uh what could be wrong in your object design?
1234. What would be wrong in your object design?
1235. can you please brief on abstract class?
1236. Can we create an object of an abstract class using an anonymous class?
1237. can we create an object of an abset class using an anonymous class?
1238. can we define the subclass in the form of anonymous sub anonymous class and instantiate
1239. So to which Java version?
1240. What are the new features available in Java 17?
1241. So have you heard about sealed classes?
1242. difference between string?
1243. Uh so what's the use of the object class in Java?
1244. what are the methods available in the object class?
1245. How does exception handling work in Java?
1246. What happens if both try and finally blocks have written statement?
1247. Because finally always execute finally blocks you also you are aware right?
1248. difference between an interface and abset class?
1249. What's like can an interface have a constructor in Java 8 or later?
1250. What are wrapper classes in Java?
1251. can you secure sensitive endpoints provided by Spring boot actuator sorry
1252. can we fetch the data by using post API post yes we can f the okay
1253. can we add objects as key in a tree map yes we can add key as a key or value we can add the objects also okay so moving ahead uh uh how
1254. can you provide a scenario where creating a custom marker interface would be beneficial Mark mhm yes uh when we are for example with the help of marker interface we
1255. how does hashmap internally work in Java yeah so so I'll tell you so
1256. how does it work so yeah so when we create hasmal to new hashmap right so by default it will create a 16 segment for that okay so 16 will be that memory will be allocated now when you say like has map
1257. can we uh uh design our own hashmap
1258. what are the some common issues in Spring framework that could be encountered and how would you
1259. how does a TR cat block work in Java and also
1260. can we use uh in stream.com conat stream
1261. what are the rapper classes uh rapper classes uh the we we use integers right in are integers uh the uh like uh so these are considered as a rapper class okay
1262. can we write multiple final blocks in Java yes sir we can write multiple final BL there's no error what's the
1263. what is exception uh and the
1264. what is a string and
1265. what is null pointer exception and how
1266. how do junit and mokito help uh unit testing in Java projects uh yeah we can use the first we need to add the dependency in the P XML file so
1267. can we uh handle this null pointer exception uh like
1268. what is circuit breaker
1269. what is a diamond problem in Java and how
1270. what is the condition for that based of that we have to create the API okay okay uh means
1271. can you share the steps like uh in controller class
1272. difference between ARR list and Ling list insertion is fast from Ling list and searching is fast from AR list okay so
1273. can you give an example where you have used a h set and a scenario where a Treet is more appropriate which one
1274. can you repeat one second what you try to say
1275. what are the ways to create an object or
1276. what are the modules of spring framework uh so sorry modules yeah yeah modules um sorry
1277. explain the internal working of spring boot right right right so uh we have the form
1278. can we create immutable classes in Java uh if yes yes yes uh okay so how
1279. what are the ways to create an object uh in Java like
1280. can you tell me some uh main features of java sorry what
1281. what are exception handlings in Java exception handling it is like two types of one is checked or unchecked okay so
1282. can we create our own C own custom exception sorry what uh
1283. can you tell me those changes okay so um like before and like after Java introduction right of hashmap yeah so
1284. can we will add a depend first we will add the dependency in pom pom.xml as spring boot Z and then in application
1285. can you tell me some Futures uh were introduced in Java 1.8 uh new Futures Java 1.8 is nothing but Java right yeah yeah can yeah yeah
