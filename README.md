# CS360
CS 360 Module 8 Journal
•	Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

Stock It is an offline-first Android inventory app built in Java that helps users track stock levels without needing an internet connection or messy spreadsheets. The goal was to address the need for fast, reliable, on-the-go item tracking while sending automated SMS alerts whenever supplies hit zero.

•	What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

To keep the layout clean on mobile screens, I built three main screens—login/registration, the inventory dashboard, and SMS settings—paired with quick pop-up dialogs. Instead of crowding rows with extra controls or forcing users onto separate forms, tapping the floating action button adds an item, tapping a row edits its quantity, and a quick delete icon removes entries, keeping everything fast and intuitive right on the main screen.

•	How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

For coding, I took a modular approach by building the local SQLite database and core CRUD operations first before connecting the UI. Keeping data logic separated from screen controllers made the code much easier to read and debug, which is a strategy I'll definitely carry into future projects.

•	How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

I tested incrementally across different Android emulators and edge cases, including invalid inputs, empty lists, test SMS alerts, and denied runtime permissions. Testing early was important because it caught layout issues fast and revealed how the app behaved when permissions were declined, ensuring core inventory tracking never crashed.

•	Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

A key challenge was handling zero-stock SMS alerts alongside Android's runtime permissions and devices without cellular hardware, like Wi-Fi-only tablets. I innovated by building a graceful fallback that checks permissions dynamically before sending texts, letting users still track inventory offline without issues if alerts are disabled or unsupported.

•	In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?
Overall, I was most successful in keeping the local SQLite database seamlessly in sync with the tap-to-edit UI dialogs. Having every quantity change, addition, or deletion immediately update both storage and the on-screen list really highlights my ability to pair clean data architecture with responsive, user-centered design.


