The Mas Money is a spending tracker designed for simplicity and convenience in your daily life. Entering your expenses requires just a few taps. Plus, the app can automatically fetch data from your bank notifications or SMS, saving you the hassle of doing it manually.

## Key Terms
**Spending** - A one-time purchase. For example, buying a 2 euro coffee.

**Expenditure** - A collection of spendings grouped together. For instance, coffee spending might be categorized under "Food" expenditure.

**Budget** - A set of planned expenditures for a specific time period. Mas Money supports budget periods such as a week, two weeks, a month, a quarter, and a year.

**Message** - A push notification or SMS captured according to the message rules.

**Message rule** - A rule crafted by the user to determine how spending messages (push notifications and SMS) are captured.

## Budget basics
The **week-based budgets** start every same day of the week, for instance, every Monday. The exact day can be configured in the budget settings.

The **month-based budgets** start every same day of the month. For instance 5 of September, then the 5 of October, etc. It also can be configured.

**Quartal** and **year-based** budgets always have a fixed start date - the beginning of the quartal and the beginning of the year respectively.

Most budgets have similar expenditure items and repeat over time. That is why we've created the **budget template** - it contains typical expenditures and each new budget is created based on them.
![image](https://user-images.githubusercontent.com/19709306/198694340-a515d64d-526f-484f-9fe2-41637ed213d3.png)

## Capturing messages
In today's world, most purchases are paid for with credit and debit cards. If your bank informs you about such operations via SMS or push notifications, you can set up automatic spending accounting.

To create a message rule go to the "Messages" tab, tap on the three dots menu and choose "Rules". On the tab that opens, click the plus button.

**Sender** - message sender name(usually this is a bank name)

**Expenditure matcher** - any word or phrase from the message body which identifies the expenditure.

**Amount matcher** - a template for recognizing the transaction amount.

**Expenditure** - an expenditure name to bind spending.

To enable this option please ensure [notification access is allowed](https://github.com/ArtemenkoAndrii/MasHome/wiki/Notification-Access)  for the Mas Money app.

### Example 1:
In this example, the sender is **BBVA Spain** and the expenditure matcher is **STARTBUCKS** (Let's bind coffee to the "Food").

The amount is **11,90 EUR** but because the exact value each time can be different we use **{amount}** as a placeholder to specify that any amount can be here.
![image](https://user-images.githubusercontent.com/19709306/201643299-930acb64-0ce2-4a7b-a6ce-91f02a1008c5.png)

### Example 2:
In this example, the sender is **Revolut** and the expenditure matcher is **Fcia** (Apparently an abbreviation for the word pharmacy).

The amount is **€8** but pay attention, it isn't the only amount in this message. So to make the amount matcher more unique we use an additional word from the message: **Paid €{amount}**. It says we are interested in any amount which starts after "Paid €" phrase.
![image](https://user-images.githubusercontent.com/19709306/201660547-856b1340-406e-45e2-9c44-c35939563a57.png)

## FAQ
**1. What currencies does Mas Money support?**

Mas Money does not have an explicit reference to currencies, but only works with numbers. Therefore, you can use any currency that uses decimals (most modern world currencies).

**2. Why does my antivirus consider the application dangerous?**

The application has the ability to capture SMS and Push Notifications, which can potentially be regarded as a threat. Happy to inform you that Mas Money keeps all the data on the local device only and NEVER shares it with whoever. Moreover, the application captures messages strictly in accordance with user rules including the ability totally turn this feature off.

**3. Why doesn't message capture work on my device?**

Some devices(for instance Xiaomi and Huawei) have their own highly customized Android skins which may require additional tweaks from the user side. Please ensure that the application is allowed to work in the background mode, it is added to the battery-saver exceptions list and allowed for the autostart.

**4. I would like to propose an extra feature for this app, what should I do?**

Please contact us at mas.home.app@gmail.com and we will answer you as soon as possible.