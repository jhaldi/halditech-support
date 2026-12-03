---
title: "Forward MyGroundBiz verification codes from an iPhone"
slug: "forward-mygroundbiz-verification-codes-from-an-iphone"
tags: [Integrations, Settlements]
summary: "Set up an iPhone Shortcuts automation that forwards only your MyGroundBiz verification-code texts to HaldiTech, so your MGB data keeps importing overnight."
---

# Forward MyGroundBiz verification codes from an iPhone

When MyGroundBiz (MGB) asks for a sign-in verification code, FedEx texts the code to the mobile phone on your MGB account. HaldiTech needs that code to keep importing your MGB data overnight. This guide sets up the iPhone that gets those texts so it automatically forwards **only** the verification-code texts to your private HaldiTech address.

You still get every code on your phone as usual. It takes about five minutes, and you only do it once.

![The whole setup in the iPhone Shortcuts app (iOS 17 to iOS 26)](img-1.gif)

## Before you start

- **The right iPhone.** Use the iPhone that receives your MGB verification texts. It needs iOS 17 or later and the built-in **Shortcuts** app. If you deleted Shortcuts, reinstall it free from the App Store.
- **Your iOS version.** Apple changed where automations live in iOS 27. To check yours, open **Settings → General → About** and look at **iOS Version**. On **iOS 27 or later**, follow [Set up on iOS 27 or later](#set-up-on-ios-27-or-later). On **iOS 17 to iOS 26**, follow [Set up on iOS 17 to iOS 26](#set-up-on-ios-17-to-ios-26).
- **Your private forwarding address.** In HaldiTech, go to **Account Settings → Integrations → MyGroundBiz** and click **MFA Forwarding** next to your business unit. If you haven't set it up yet, check the three boxes and click **Set Up Forwarding**. You'll see an address that starts with `https://fcssmsreceiver.azurewebsites.net/api/mgb/mfa/`.
- **Get the address onto the iPhone.** The easiest way is to sign in to HaldiTech in Safari on the iPhone, open the same **MFA Forwarding** screen, and tap the copy icon next to the address. Each business unit has its own address, so if you have more than one, set up one automation per business unit.

> **Keep the address private.** It works like a password: anyone who has it can send codes for your business unit. Don't email or text it to anyone. If you think it was exposed, click **Regenerate Address** in HaldiTech and update the automation with the new one.

## Set up on iOS 27 or later

In iOS 27 the Shortcuts app no longer has an **Automation** tab at the bottom. You start an automation from the **+** button, and saved automations are listed under **Library → Automation**.

1. **Start a new automation.** Open **Shortcuts** and tap the round **+** at the bottom. In the panel at the bottom, tap **Automation**, then choose **Message**.

   ![The Automation list with Message under Communication](img-15.png)

2. **Only react to MGB verification texts.** The trigger reads *When I receive a message where Sender is Sender*. Tap the first **Sender** and choose **Message**. Then tap **Text**, type `PurpleID verification code` exactly, and tap the blue **✓** on the keyboard. It should read *When I receive a message where Message contains PurpleID verification code*.

   ![The trigger set to Message contains PurpleID verification code](img-16.png)

3. **Run it without asking.** Tap the small arrow after **where**. Make sure **Automation** is on and **Confirm Before Run** is off (it starts off). The codes arrive in the evening, so the automation can't wait for you to confirm it.

   ![Automation on and Confirm Before Run off](img-17.png)

4. **Let it run while the iPhone is locked.** Tap the **ⓘ** button at the bottom, then **Privacy**. Make sure **Allow Running When Locked** is on (it starts on). Tap the back arrow, then the blue **✓** to close **Details**.

   ![Allow Running When Locked turned on](img-18.png)

5. **Add the action.** In **Search** at the bottom, type `Get Contents of URL` and tap it.
6. **Paste your private address.** Tap the blue **URL** placeholder and paste your private forwarding address. Then tap the small arrow at the end of the address.
7. **Set the method to POST.** Tap **Method** (it says **GET**) and choose **POST**. **Request Body** then shows **JSON**; leave it as is.
8. **Send the message text.** Tap the green **+** next to **Add new field** and choose **Text**. In **Key**, type `message`. Tap the **Text** box next to it, then tap **Select Variable** above the keyboard. A blue **Message** bubble appears under the trigger; tap it.

   ![Select Variable with the Message bubble under the trigger](img-19.png)

   Tap the **Message** bubble now in the field and choose **Content**. Swipe the panel down to close it.

   ![Message options with Content selected](img-20.png)

9. **Send who the text is from.** Add a second field the same way: **+** → **Text**, type `sender` as the key, **Select Variable** → **Message**, then tap the bubble and choose **Sender**.
10. **Check and save.** Your action should show your address, **Method POST**, **Request Body JSON**, `message` = **Content** and `sender` = **Sender**. There's no save button: tap the back arrow at the top left and it's saved.

    ![The finished action with both fields](img-21.png)

    The automation now appears under **Library → Automation** (from **All Shortcuts**, tap the back arrow to reach **Library**). The shortcut it runs is named **Get Contents of URL**. To rename it, tap the name at the top of the editor and choose **Rename**.

    ![The saved automation under Library → Automation](img-22.png)

## Set up on iOS 17 to iOS 26

## Step 1. Start a new automation.

Open **Shortcuts**, tap **Automation** at the bottom, then tap **New Automation**. If you already have automations, tap **+** at the top right instead.

![Automation tab with the New Automation button](img-2.png)

## Step 2. Choose Message.

Tap **Message**.

![List of automation triggers with Message highlighted](img-3.png)

## Step 3. Only react to MGB verification texts.

Tap **Choose** next to **Message Contains**, type `PurpleID verification code` exactly, and tap **Done**.

![Message Contains box with PurpleID verification code typed in](img-4.png)

*Optional:* to be stricter, also tap **Sender** and choose the number your codes come from. It's usually **65821**, but check a recent code text on your phone.

## Step 4. Run it without asking.

Tap **Run Immediately** so a check mark shows next to it, then tap **Next**. The codes arrive in the evening, so the automation can't wait for you to confirm it.

![Run Immediately selected, and the Next button](img-5.png)

## Step 5. Add the Get Contents of URL action.

Tap **Create New Shortcut**. In **Search Actions** at the bottom, type `Get Contents of URL` and tap it.

![Search results with Get Contents of URL highlighted](img-6.png)

## Step 6. Paste your private address.

Tap the blue **URL** placeholder and paste your private forwarding address. Then tap the small arrow at the end of the address to show more options.

![The address pasted into the action, with the arrow highlighted](img-7.png)

## Step 7. Set the method to POST.

Tap **Method** (it says **GET**) and choose **POST**. **Request Body** then shows **JSON**; leave it as is.

![Method menu with POST highlighted](img-8.png)

## Step 8. Send the message text.

1. Tap the green **+** next to **Add new field** and choose **Text**.
2. In **Key**, type `message`.
3. Tap the **Text** box next to it, tap **Select Variable** above the keyboard, and tap **Shortcut Input**.
4. Tap the blue **Shortcut Input** bubble in the field and choose **Content**. Swipe the panel down to close it.

![POST and JSON set, with the green Add new field button highlighted](img-9.png)

![Shortcut Input options with Content highlighted](img-10.png)

## Step 9. Send who the text is from.

Add a second field the same way: tap **+** → **Text**, type `sender` as the key, choose **Select Variable → Shortcut Input**, then tap the bubble and choose **Sender**.

![Shortcut Input options with Sender highlighted](img-11.png)

## Step 10. Check and save.

Your action should show your address, **Method POST**, **Request Body JSON**, `message` = **Content** and `sender` = **Sender**. Tap the blue **✓** at the top right to save.

![The finished action with both fields, and the save check mark highlighted](img-12.png)

The automation now appears in your Automation list:

![The saved automation in the Automation list](img-13.png)

## Keep it working

- Keep the iPhone switched on and connected (Wi-Fi or cellular) in the evening. HaldiTech signs in to MGB roughly **7 PM to 1 AM Central**.
- If you click **Regenerate Address** in HaldiTech, open the automation, tap **Get Contents of URL**, and paste the new address over the old one.
- To stop forwarding, click **Turn Off Forwarding** in HaldiTech, then delete the automation on the iPhone (swipe left on it in the Automation list; on iOS 27, touch and hold it under **Library → Automation** and tap **Delete**, then delete the **Get Contents of URL** shortcut from **All Shortcuts** the same way).
- On iOS 27 or later, your automations are under **Library → Automation** in Shortcuts, not on a tab at the bottom. If you set this up before updating to iOS 27, it should keep working. Check that it's still listed there and that **Confirm Before Run** is still off (touch and hold the automation to see it).

## Troubleshooting

**Shortcuts closed when I tapped Add new field.** This can happen the first time you add a field to a brand-new automation. Your work so far is saved. Open **Shortcuts → Automation**, tap your automation, tap **Get Contents of URL**, tap the arrow next to the address, and carry on from Step 8. Tap the green **+** itself rather than the words.

![The saved automation reopened, with Get Contents of URL highlighted](img-14.png)

**HaldiTech says it didn't get a code.**

- Check the automation is still in your Automation list and set to **Run Immediately** (on iOS 27: **Library → Automation**, with **Confirm Before Run** off and **Allow Running When Locked** on).
- Check the **Message Contains** text is exactly `PurpleID verification code`.
- Check the address in the action matches the one in HaldiTech. If you regenerated it, update the action.
- Make sure the iPhone was on and connected at the time.

Using an Android phone? See [Forward MyGroundBiz verification codes from an Android phone](/support/forward-mygroundbiz-verification-codes-from-an-android-phone).

Still stuck? Email [support@halditech.com](mailto:support@halditech.com). Please never include your forwarding address in the email.
