---
title: 'Enable Captcha'
---

Enable a captcha on the subscription form to block spam sign-ups. Membership Pro uses the captcha plugin that you set in Joomla, so you can use any captcha plugin you like.

1. Set up a captcha plugin in Joomla. For Google reCAPTCHA, see the [Joomla documentation](https://docs.joomla.org/J3.x:Google_ReCaptcha). Make sure the plugin is enabled in **System -> Plugins**.
2. Go to **System -> Global Configuration** and set **Default Captcha** to the plugin you want to use.
3. Go to **Membership Pro -> Configuration**. On the **General** tab, in **Subscription Settings**, set **Enable Captcha** to **Yes**.

The captcha now appears on the subscription form for all visitors, including logged-in users, and the answer is checked when the form is submitted.

>>>>>> If **Enable Captcha** is **Yes** but the captcha plugin is not enabled in Joomla, the form shows the error "You need to enable Joomla captcha so that captcha can be used in Membership Pro" and no captcha is displayed. If **Default Captcha** is empty, Membership Pro tries the **reCAPTCHA** plugin.

## Other Spam Protection

The **Anti-Spam Settings** tab in **Membership Pro -> Configuration** adds protection that does not need a captcha:

- **Honeypot Field Name** and **Honeypot Field Css Class**: Membership Pro adds a hidden field to the form. Bots tend to fill it in, and the submission is then rejected. Change the defaults only if you hide the field with your own CSS.
- **Minimum Form Time (in Seconds)**: blocks submissions that arrive faster than a person could fill in the form. Leave it empty to disable.
- **Maximum Form Submissions Per Session**: blocks a visitor who submits the form more than this number of times in one session. Leave it empty to disable.
