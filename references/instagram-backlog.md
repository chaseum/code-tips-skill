# S4 Codes Instagram Reels

The signed-in [Reels grid](https://www.instagram.com/s4.codes/reels/) exposed 77 unique links on 2026-11-26. Scrolling stopped returning new links. Each row has metadata from its direct Reel URL. Initial review completed against timestamped local transcripts and sampled frames. Technical lessons are mapped to the [developer rules](developer-rules.md) and the [design-pattern guide](design-patterns.md) by ID. Six posts had no applicable code guidance. The 2026-12-03 review added three matching Reels for a total of 80 entries. Dates are Central.

| Reel | Posted | Caption excerpt or topic | Status |
| --- | --- | --- | --- |
| [DgcgWYrT9Cc](https://www.instagram.com/reel/DgcgWYrT9Cc/) | 2026-12-02 | Give leaves and nested groups a shared operation. | DP-08 |
| [DgXWtPATekB](https://www.instagram.com/reel/DgXWtPATekB/) | 2026-11-30 | Vary policies and implementations independently. | DP-07 |
| [DgSNMJ6TIqF](https://www.instagram.com/reel/DgSNMJ6TIqF/) | 2026-11-28 | Wrap an incompatible interface for an existing caller. | DP-06 |
| [DgNDf8zT71M](https://www.instagram.com/reel/DgNDf8zT71M/) | 2026-11-26 | Singleton Design Pattern - Make sure a class has exactly one instance, with one shared point of access. | DP-01 |
| [DgKevsFz6ku](https://www.instagram.com/reel/DgKevsFz6ku/) | 2026-11-25 | Prototype Design Pattern - Create new objects by cloning an existing one instead of building from scratch. | DP-02 |
| [DgCwWnvzlnd](https://www.instagram.com/reel/DgCwWnvzlnd/) | 2026-11-22 | Builder Design Pattern - Build a complex object step by step instead of through one giant constructor. | DP-03 |
| [Df2Bb3rMPUr](https://www.instagram.com/reel/Df2Bb3rMPUr/) | 2026-11-17 | Abstract Design Pattern - Full video available on Youtube | DP-04 |
| [Dfw16JTsY56](https://www.instagram.com/reel/Dfw16JTsY56/) | 2026-11-15 | Skip it when only one place creates the class. A plain "new" is fine there, and a factory is just an extra file to read. | DP-05 |
| [DfetS4HTGtr](https://www.instagram.com/reel/DfetS4HTGtr/) | 2026-11-08 | You don't need an interface for everything. Put one in front of what changes, like the database or a payment provider, and depend on stab… | Rule 10.8 |
| [DfZjsFyzB_T](https://www.instagram.com/reel/DfZjsFyzB_T/) | 2026-11-06 | Write interfaces from the caller's side. Name them after what one client needs, not after everything a class can do. | Rule 10.5 |
| [DfUdU6fset_](https://www.instagram.com/reel/DfUdU6fset_/) | 2026-11-04 | Spot it in real code: a caller that checks instanceof before calling a method. That check is a subclass that couldn't keep its parent's p… | Rule 10.7 |
| [De4Ln6LMOGq](https://www.instagram.com/reel/De4Ln6LMOGq/) | 2026-10-24 | Git & GitHub Essentials Course is live on my website 🙌 | Outside catalog |
| [DerNZlmDMU8](https://www.instagram.com/reel/DerNZlmDMU8/) | 2026-10-19 | No code is closed against every change. Strategic closure means choosing which changes to protect against, based on the ones that actuall… | Rule 10.6 |
| [Deg6MV0jAhI](https://www.instagram.com/reel/Deg6MV0jAhI/) | 2026-10-15 | The Open-Closed Principle: software should be open for extension but closed for modification. New behavior comes in as new code, and the … | Rule 10.6 |
| [DeWnAx0DPpl](https://www.instagram.com/reel/DeWnAx0DPpl/) | 2026-10-11 | A class with one reason to change can be changed, tested and reused without dragging the rest of the code along. | Rule 10.1 |
| [DeMT0xMDKJo](https://www.instagram.com/reel/DeMT0xMDKJo/) | 2026-10-07 | A reason to change is an actor, a group of people who can demand a change. One actor, one class. | Rule 10.1 |
| [DeCAMywMIwN](https://www.instagram.com/reel/DeCAMywMIwN/) | 2026-10-03 | The Single Responsibility Principle: a class should have one job, and only one reason to change. | Rule 10.1 |
| [Dd6SM-vDGg0](https://www.instagram.com/reel/Dd6SM-vDGg0/) | 2026-09-30 | Split when the code asks for it, not when a rule does. | Rule 10.4 |
| [Ddv_ArSDG5s](https://www.instagram.com/reel/Ddv_ArSDG5s/) | 2026-09-26 | Don’t refactor on a guess: wait for a real requirement, reshape the code to make room for that change, and only then add the new feature. | Rule 2.5 |
| [DdoQpP6jGsI](https://www.instagram.com/reel/DdoQpP6jGsI/) | 2026-09-23 | Is your module declaring the workflow, or doing the work? If the answer is both, move the detail out. | Rule 10.3 |
| [DdgiSIqDBFd](https://www.instagram.com/reel/DdgiSIqDBFd/) | 2026-09-20 | Stop splitting long functions by length. Split them where the data stops being shared. | Covered by rule 10.2 |
| [DdYz7x6jObL](https://www.instagram.com/reel/DdYz7x6jObL/) | 2026-09-17 | When a method depends entirely on another object’s data, move the method to the data. | Rule 7.6 |
| [DdBovW2DG6H](https://www.instagram.com/reel/DdBovW2DG6H/) | 2026-09-08 | A class you have to argue a name for is a class you haven't finished designing. | Rule 10.1 |
| [Dc3VnZgDEYY](https://www.instagram.com/reel/Dc3VnZgDEYY/) | 2026-09-04 | Stop arguing about how long a function's name should be. Count its neighbours: the words in a name exist to tell it apart from the things… | Rule 1.12 |
| [DcvnJyKDG7u](https://www.instagram.com/reel/DcvnJyKDG7u/) | 2026-09-01 | Don't name a function after what the code does. Name it after why you'd call it. | Rule 1.13 |
| [Dcn4zfVjNn0](https://www.instagram.com/reel/Dcn4zfVjNn0/) | 2026-08-29 | Stop reading private as access control. Read it as a promise about what's allowed to change. | Rule 7.1 |
| [DcbIKSLs87X](https://www.instagram.com/reel/DcbIKSLs87X/) | 2026-08-24 | F.I.R.S.T: Fast, Independent, Repeatable, Self-Validating, Timely | Rule 9.6 |
| [DcQ0n_hMmum](https://www.instagram.com/reel/DcQ0n_hMmum/) | 2026-08-20 | One test, one promise. | Rule 9.5 |
| [DcJNLxTs34M](https://www.instagram.com/reel/DcJNLxTs34M/) | 2026-08-17 | Build the world, run the action, check the result. | Rule 9.4 |
| [DcECsprM0CU](https://www.instagram.com/reel/DcECsprM0CU/) | 2026-08-15 | Stop guarding code you're afraid of. Write the tests that make you willing to change it | Rule 9.3 |
| [DcBSzKNMHDM](https://www.instagram.com/reel/DcBSzKNMHDM/) | 2026-08-14 | Hold your test to production's standard, or production will sink to theirs. | Rule 9.2 |
| [Db5jfKYMAhl](https://www.instagram.com/reel/Db5jfKYMAhl/) | 2026-08-11 | Stop writing code your tests didn't ask for. | Rule 9.1 |
| [Db0YGqtsEyn](https://www.instagram.com/reel/Db0YGqtsEyn/) | 2026-08-09 | Translate at the border, not in the conversation. | Rules 8.4 and 10.8 |
| [DbvUWMws1qo](https://www.instagram.com/reel/DbvUWMws1qo/) | 2026-08-07 | You can't stop a library from changing but you can decide how much of your code it touches. | Rules 8.4 and 10.8 |
| [Daklk7rsGXU](https://www.instagram.com/reel/Daklk7rsGXU/) | 2026-07-09 | Don't guard against null. Stop returning it. | Rule 8.6 |
| [DaK7OlVMBPd](https://www.instagram.com/reel/DaK7OlVMBPd/) | 2026-06-29 | Stop using "catch" as an "if". | Rule 8.5 |
| [DZ5OH_qM9xm](https://www.instagram.com/reel/DZ5OH_qM9xm/) | 2026-06-22 | Stop catching a library's exceptions directly. Wrap third party APIs and design stays yours. | Rule 8.4 |
| [DXbyPqdDM3V](https://www.instagram.com/reel/DXbyPqdDM3V/) | 2026-04-22 | Define the contract before you write the logic. | Rule 8.3 |
| [DXCKGdvjAzi](https://www.instagram.com/reel/DXCKGdvjAzi/) | 2026-04-12 | Use exceptions, not return codes. Let your algorithm breathe. | Rules 8.1 and 8.2 |
| [DW31PHfDK3o](https://www.instagram.com/reel/DW31PHfDK3o/) | 2026-04-08 | Pick a side, your class can't be both. | Rule 7.5 |
| [DWwUowfjC-s](https://www.instagram.com/reel/DWwUowfjC-s/) | 2026-04-05 | Stop chaining through strangers. | Rule 7.4 |
| [DWlwtXsjJfk](https://www.instagram.com/reel/DWlwtXsjJfk/) | 2026-04-01 | Everything doesn't need to be an object. Before you write your next class, ask yourself, are you more likely to add new data types, or ne… | Rule 7.3 |
| [DWO1ERxDHHL](https://www.instagram.com/reel/DWO1ERxDHHL/) | 2026-03-23 | Instead of exposing data, expose behavior. | Rules 7.1 and 7.2 |
| [DV_Or31DG14](https://www.instagram.com/reel/DV_Or31DG14/) | 2026-03-17 | Declare variables close to their usage. Group class properties in one place. Let the team decide the rest. | Rule 6.3 |
| [DV3Y1FuDEM-](https://www.instagram.com/reel/DV3Y1FuDEM-/) | 2026-03-14 | The simplest formatting rules do the most heavy lifting. | Rule 6.2 |
| [DVtMSllDFNU](https://www.instagram.com/reel/DVtMSllDFNU/) | 2026-03-10 | Highest-level function at the top, every definition below its caller, and related functions grouped by purpose. | Rule 6.1 |
| [DVn-qNDjOvP](https://www.instagram.com/reel/DVn-qNDjOvP/) | 2026-03-08 | Stop commenting what your code does. Rename it, extract it, and let it explain itself. | Rule 5.5 |
| [DViyOkojFHj](https://www.instagram.com/reel/DViyOkojFHj/) | 2026-03-06 | Comments should communicate, not confuse. If your team can't read it instantly, rewrite it. | Rule 5.9 |
| [DVd1IFtDJk2](https://www.instagram.com/reel/DVd1IFtDJk2/) | 2026-03-04 | When comments apologize for structure, the structure needs to change. | Rule 5.8 |
| [DVWESEtDKDh](https://www.instagram.com/reel/DVWESEtDKDh/) | 2026-03-01 | Commented code, attributions, changelogs — git handles all of it. | Rule 5.7 |
| [DVLhPz8ktzL](https://www.instagram.com/reel/DVLhPz8ktzL/) | 2026-02-25 | Comments should clarify, not confuse. | Rule 5.6 |
| [DVEI1PHDNeR](https://www.instagram.com/reel/DVEI1PHDNeR/) | 2026-02-22 | If the code already says it, the comment is noise. | Rule 5.5 |
| [DU8SrsfDHHl](https://www.instagram.com/reel/DU8SrsfDHHl/) | 2026-02-19 | Your team reads the code. The world reads the docs. | Rule 5.4 |
| [DU0hSsQjIii](https://www.instagram.com/reel/DU0hSsQjIii/) | 2026-02-16 | Comments are good when they protect code from well-meaning mistakes | Rule 5.3 |
| [DUsxtCHjCql](https://www.instagram.com/reel/DUsxtCHjCql/) | 2026-02-13 | Good comments: Codes tell you how. Comments tell you why! | Rule 5.2 |
| [DUqbSP-DPix](https://www.instagram.com/reel/DUqbSP-DPix/) | 2026-02-12 | Code evolves, comments may not. | Rule 5.1 |
| [DUibNCKjGkR](https://www.instagram.com/reel/DUibNCKjGkR/) | 2026-02-09 | It's okay if your first draft is messy, Just don't leave it that way. | Rule 2.5 |
| [DUfz5xZDDkH](https://www.instagram.com/reel/DUfz5xZDDkH/) | 2026-02-08 | DRY: Every piece of knowledge must have a single, unambiguous, authoritative representation within a system. | Rule 4.1 |
| [DUYPbhejDlJ](https://www.instagram.com/reel/DUYPbhejDlJ/) | 2026-02-05 | Avoid error codes, use try/catch instead. | Rule 8.1 |
| [DUQSWSvEpHO](https://www.instagram.com/reel/DUQSWSvEpHO/) | 2026-02-02 | Your function should either Do something or Answer something, but never both. | Rule 3.5 |
| [DUIoSnnDJiH](https://www.instagram.com/reel/DUIoSnnDJiH/) | 2026-01-30 | A side effect occurs when a function modifies state outside its own scope or interacts with the outside world | Rule 3.4 |
| [DT-R8E6jN_B](https://www.instagram.com/reel/DT-R8E6jN_B/) | 2026-01-26 | Not all arguments pairs belong together and triads are difficult but naming can help. | Rule 3.3 |
| [DTxLoTeDPnp](https://www.instagram.com/reel/DTxLoTeDPnp/) | 2026-01-21 | Asking, Transforming and Handling events are the main reasons a function should take a single argument. | Rules 3.1 and 3.2 |
| [DTpJQMSDOhT](https://www.instagram.com/reel/DTpJQMSDOhT/) | 2026-01-18 | Keep your argument count low to reduce mental weight | Rule 3.1 |
| [DTXeGwfjD_I](https://www.instagram.com/reel/DTXeGwfjD_I/) | 2026-01-11 | Keep your high-level logic clean: bury the switch. | Rule 2.4 |
| [DTNg-ItjLCd](https://www.instagram.com/reel/DTNg-ItjLCd/) | 2026-01-07 | Mixing high level and low level is always confusing and obscures the code's intent. | Rule 2.3 |
| [DTDVOlfjDow](https://www.instagram.com/reel/DTDVOlfjDow/) | 2026-01-03 | Every function should be transparently obvious and tell a story that leads the reader naturally to the next step. If your function is div… | Rule 2.2 |
| [DSzikP8DI-0](https://www.instagram.com/reel/DSzikP8DI-0/) | 2025-12-28 | Massive functions bury business logic under low-level details. Extracting them makes your code document itself. | Rules 2.1 and 2.3 |
| [DSmj3wfjFfe](https://www.instagram.com/reel/DSmj3wfjFfe/) | 2025-12-23 | Clarity is King. Stop making your readers decode your names. | Rule 1.11 |
| [DShYxIADHCe](https://www.instagram.com/reel/DShYxIADHCe/) | 2025-12-21 | Let your tools handle the types while you focus on logic 🙌 | Rule 1.10 |
| [DSXmjfykkSk](https://www.instagram.com/reel/DSXmjfykkSk/) | 2025-12-17 | Searchable names make the code navigable | Rule 1.9 |
| [DSSeZIVjCMX](https://www.instagram.com/reel/DSSeZIVjCMX/) | 2025-12-15 | Caffeine n me | Outside catalog |
| [DSP4W8djGib](https://www.instagram.com/reel/DSP4W8djGib/) | 2025-12-14 | Your code is read by humans, so make it sound like human language | Rule 1.8 |
| [DSH1TJXjBSN](https://www.instagram.com/reel/DSH1TJXjBSN/) | 2025-12-11 | If you have to check the implementation to understand the name, the name failed. | Rules 1.5–1.7 |
| [DSAqZarjLyt](https://www.instagram.com/reel/DSAqZarjLyt/) | 2025-12-08 | Trust in code starts with honest naming. If a name promises something it doesn't deliver—like calling a Map a List—you are creating disin… | Rule 1.4 |
| [DR4Yk1mjJX1](https://www.instagram.com/reel/DR4Yk1mjJX1/) | 2025-12-05 | Code is written once, but read hundreds of times. If a developer has to look at the rest of the code to understand what a variable means,… | Rules 1.1–1.3 |
| [DRPZmyADMT_](https://www.instagram.com/reel/DRPZmyADMT_/) | 2025-11-19 | No caption | Outside catalog |
| [DO4CSRjjPJx](https://www.instagram.com/reel/DO4CSRjjPJx/) | 2025-09-21 | At it. | Outside catalog |
| [DOWwm1kkgEd](https://www.instagram.com/reel/DOWwm1kkgEd/) | 2025-09-08 | My little corner. | Outside catalog |
| [C87ugD_AHh9](https://www.instagram.com/reel/C87ugD_AHh9/) | 2024-07-02 | Responsive design magic with | Outside catalog |
