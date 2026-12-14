# User Guide Sample

## Setting Up Two-Factor Authentication

This sample demonstrates a task-based user guide written for non-technical end users. It walks through enabling two-factor authentication (2FA) with clear steps, expected outcomes, and troubleshooting tips.

**Documentation Type:** How-To Guide / User Guide
**Audience:** End users, non-technical
**Skills Demonstrated:** Task-oriented writing, progressive disclosure, visual cues, accessibility

---

# How to Enable Two-Factor Authentication

Two-factor authentication (2FA) adds an extra layer of security to your account. After enabling 2FA, you'll need both your password and a verification code from your phone to sign in.

**Time required:** 5 minutes
**What you'll need:**
- A smartphone with an authenticator app installed (Google Authenticator, Microsoft Authenticator, or Authy)
- Access to your account settings

---

## Before You Begin

Download an authenticator app if you don't have one:

| App | iOS | Android |
|-----|-----|---------|
| Google Authenticator | [App Store](https://apps.apple.com) | [Play Store](https://play.google.com) |
| Microsoft Authenticator | [App Store](https://apps.apple.com) | [Play Store](https://play.google.com) |
| Authy | [App Store](https://apps.apple.com) | [Play Store](https://play.google.com) |

> **Tip:** Authy allows cloud backup of your codes, making it easier to recover if you lose your phone.

---

## Step 1: Access Security Settings

1. Sign in to your account at **dashboard.example.com**
2. Click your **profile icon** in the top-right corner
3. Select **Settings** from the dropdown menu
4. Click **Security** in the left sidebar

You should see the Security settings page with options for password and two-factor authentication.

---

## Step 2: Start 2FA Setup

1. Find the **Two-Factor Authentication** section
2. Click the **Enable 2FA** button

A setup wizard will appear showing a QR code.

> **Important:** Do not close this window until setup is complete. If you close it, you'll need to start over.

---

## Step 3: Scan the QR Code

1. Open your authenticator app on your phone
2. Tap the **+** (add) button
3. Select **Scan QR code** (or "Scan barcode")
4. Point your phone's camera at the QR code on your screen

Your authenticator app will automatically add the account and start generating 6-digit codes.

**Can't scan the QR code?** Click "Enter code manually" below the QR code, then type the secret key into your authenticator app.

---

## Step 4: Enter the Verification Code

1. Look at your authenticator app — you'll see a 6-digit code
2. Enter this code in the **Verification code** field on the website
3. Click **Verify**

> **Note:** Codes refresh every 30 seconds. If your code is about to expire (the timer is almost empty), wait for a new code.

---

## Step 5: Save Your Backup Codes

After verification, you'll see a list of **backup codes**. These are one-time-use codes that let you sign in if you lose access to your phone.

1. Click **Download backup codes** to save them as a file, or
2. Click **Copy** to copy them to your clipboard

**Store these codes safely:**
- Save them in a password manager
- Print them and keep in a secure location
- Do NOT store them on your phone (if you lose your phone, you lose the codes)

> **Warning:** Backup codes cannot be viewed again after you close this window. If you lose them, you'll need to generate new ones.

---

## Step 6: Confirm Setup Complete

1. Click **Done** to finish setup
2. You should see a green checkmark next to "Two-Factor Authentication" in your security settings

**Congratulations!** Your account is now protected with two-factor authentication.

---

## Signing In with 2FA

After enabling 2FA, here's what signing in looks like:

1. Enter your email and password as usual
2. When prompted, open your authenticator app
3. Enter the 6-digit code shown in the app
4. Click **Verify**

You'll be signed in after the code is verified.

**Lost your phone?** Use one of your backup codes instead of the authenticator code.

---

## Managing Your 2FA Settings

### Viewing Your Backup Codes

If you need to see your remaining backup codes:

1. Go to **Settings > Security**
2. Click **View backup codes** under Two-Factor Authentication
3. Enter your password to confirm

### Generating New Backup Codes

If you've used most of your backup codes or think they may be compromised:

1. Go to **Settings > Security**
2. Click **Regenerate backup codes**
3. Enter your password to confirm
4. Save the new codes — your old codes will no longer work

### Disabling 2FA

To turn off two-factor authentication:

1. Go to **Settings > Security**
2. Click **Disable 2FA**
3. Enter your password and a verification code to confirm

> **Note:** Disabling 2FA makes your account less secure. Only disable it if necessary.

---

## Troubleshooting

### "Invalid code" error

**Cause:** The code you entered is incorrect or expired.

**Solution:**
1. Make sure you're entering the code for the correct account (check the account name in your authenticator app)
2. Wait for a fresh code — codes refresh every 30 seconds
3. Check that your phone's time is correct (Settings > Date & Time > Set Automatically)

### Code doesn't work even with correct time

**Cause:** Time sync issue between your phone and our servers.

**Solution:**
1. In Google Authenticator: Settings > Time correction for codes > Sync now
2. In Microsoft Authenticator: Settings > Accounts > (select account) > Sync time
3. In Authy: Settings > Accounts > (select account) > Sync

### Lost access to authenticator app

**Solution:** Use one of your backup codes to sign in, then set up 2FA again on your new device.

If you don't have backup codes, contact support with proof of identity to recover your account.

### "2FA is required" but you never enabled it

**Cause:** An administrator may have enabled 2FA for your organization.

**Solution:** Contact your IT administrator for help setting up 2FA.

---

## Security Best Practices

- **Don't share your verification codes** — We will never ask for them
- **Use a unique password** — Don't reuse passwords from other sites
- **Keep backup codes secure** — Treat them like a spare key to your house
- **Review login activity** — Check Settings > Security > Login history periodically

---

## Related Articles

- [How to Change Your Password](#)
- [What to Do If Your Account Is Compromised](#)
- [Understanding Login Notifications](#)

---

## Need Help?

If you're having trouble with two-factor authentication:

- **Email:** support@example.com
- **Help Center:** help.example.com
- **Live Chat:** Available 9 AM – 6 PM EST, Monday – Friday
