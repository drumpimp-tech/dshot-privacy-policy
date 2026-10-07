# Privacy Policy for D-Shot

**Last updated: October 7, 2026**

## Overview

D-Shot ("the App") is a cinematography analysis tool that uses AI to analyze video frames and photos and generate cinematic prompts. This privacy policy explains how we handle your data.

## Data We Do Not Collect

D-Shot does not collect, store, or share:
- Your name or personal identity
- Your email address
- Your location
- Your contacts
- Any account information

## Data Stored on Your Device

The following data is stored **locally on your device only** using UserDefaults:
- Saved analysis sessions
- Scene prompts you have generated
- Star ratings you have assigned to scenes

This data never leaves your device and is not accessible to us.

## Videos and Images

Videos you upload, frames extracted from them, and photos you choose to analyze are processed temporarily in memory and sent to our secure Firebase Cloud Function for AI analysis. We do not store, log, or retain your videos, photos, or frames on any server.

## AI Analysis

Scene analysis is powered by Anthropic's Claude API. Your video frames and the photos you choose are sent to Claude for analysis via our Firebase proxy. Anthropic's privacy policy applies to this processing and can be found at https://www.anthropic.com/privacy

## Firebase

We use Google Firebase to securely proxy API requests. Firebase does not store your video content. Google's privacy policy applies and can be found at https://policies.google.com/privacy

## YouTube URLs

If you enter a YouTube URL, the video ID is used solely to fetch thumbnail images for analysis. We do not store YouTube URLs or associate them with any user identity.

## Children's Privacy

D-Shot is not directed at children under 13. We do not knowingly collect any data from children.

## Changes to This Policy

We may update this privacy policy from time to time. Changes will be posted at this URL with an updated date.

## AI Processing and User Media (Photos/Videos)

D-Shot utilizes advanced artificial intelligence to provide cinematic scene breakdowns. To provide this functionality, we must process your media off-device. Please read carefully to understand how your data is handled:

* **What We Collect:** When you analyze a video, D-Shot does not upload or store your entire video file. Instead, the app locally extracts a limited number of static image frames from the video.
* **Photos:** When you analyze photos, D-Shot sends only the photos you select in the system photo picker (up to 12 at a time), never your whole library. Each photo is reduced to at most 1024 pixels on its longest side and re-encoded before it is sent, so location data and other photo metadata are not included. D-Shot does not need, and does not request, access to your photo library.
* **Third-Party AI Providers:** These extracted image frames and selected photos, along with their timestamps, are securely transmitted to our third-party AI provider, **Anthropic (Claude AI)**, which analyzes the images to generate the text prompts.
* **Secure Transit:** Your data is routed securely through our proprietary proxy servers hosted on Google Firebase to ensure secure transmission and protect our infrastructure. 
* **Data Retention & Privacy:** We do not persistently store your image frames on our servers. The data shared with Anthropic is processed ephemerally to fulfill your request. Your image frames and generated prompts are **not** used by Anthropic to train their foundational AI models, and the data is deleted from their servers after processing in accordance with their enterprise data retention policies.

## Contact

If you have questions about this privacy policy, contact us at:
**drumpimp.tech@gmail.com**
# dshot-privacy-policy
