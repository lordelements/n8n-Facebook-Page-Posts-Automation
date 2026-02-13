# Facebook Page Posts Automation

Automate posting to your Facebook Page using AI-driven content generation, image creation, and scheduling. This workflow uses **n8n** to fetch pending topics from Google Sheets, generate high-quality social media posts, create images via AI, and post them automatically to Facebook. Notifications are also sent via Gmail.

---

## Workflow Overview

**Name:** Facebook Page Posts Automation  
**Platform:** Facebook  
**Tools Used:**  
- n8n (automation platform)  
- Google Sheets (topic source & post tracking)  
- AI Agents (content generation)  
- OpenRouter & Google Gemini (language models)  
- HuggingFace Stable Diffusion (image generation)  
- Facebook Graph API (posting)  
- Gmail (notifications)  

---

## Workflow Steps

1. **Schedule Trigger**  
   - Triggered daily at a specified hour to start the workflow.

2. **Get row(s) in sheet**  
   - Fetches pending topics from Google Sheets (`Status = pending`).

3. **If Node**  
   - Checks if the topic status is pending. Only pending topics proceed.

4. **AI Content Generation (AI Agent)**  
   - Generates **one high-quality social media post per topic**.
   - Output includes:
     - `title` (ALL CAPS)
     - `caption` (~300 characters, with emojis & hashtags)
     - `description` (~800 characters, informative)
     - `image_prompt` (for AI image generation)

5. **Clean The AI Generated Output**  
   - Sanitizes AI JSON output and ensures it conforms to the required format.

6. **Generate Images (Stable Diffusion)**  
   - Creates a visual asset for the post using the `image_prompt`.

7. **Wait Node**  
   - Random delay (30–60 seconds) before posting to mimic human behavior.

8. **HTTP Request (Upload Image)**  
   - Uploads generated image to **ImgBB** to obtain a shareable URL.

9. **Facebook Graph API**  
   - Posts the generated message and image to the Facebook Page.

10. **Send a message via Gmail**  
    - Sends a confirmation email including the post title, caption, description, and thumbnail.

11. **Update row in Google Sheet**  
    - Updates the row:
      - `Status` → `posted`
      - `Post ID` → Facebook post ID
      - `Post Time` → Timestamp
      - `Message Posts Created` → Full post content

---

## Inputs

- **Topic:** From Google Sheets column `Topic`  
- **Platform:** Facebook  
- **Tone:** e.g., Educational, Informative  
- **Status:** Only `pending` topics are processed

---

## AI Content Rules

- `title` must be **ALL CAPS**  
- `caption` ≈ 300 characters, engaging with emojis & hashtags  
- `description` ≈ 800 characters, professional and informative  
- `image_prompt` → Highly detailed, realistic, visually compelling  
- Strict JSON output required  
- Do **not** include explanations, comments, markdown, or extra text  

---

## Notes

- Workflow ensures **one post per pending topic**.  
- Randomized wait times prevent Facebook rate-limit issues.  
- Gmail notifications provide a record of posted content.  
- Compatible with **n8n v1.122.5+** (self-hosted or cloud).

---

## References

- [n8n Documentation](https://docs.n8n.io/)  
- [Facebook Graph API](https://developers.facebook.com/docs/graph-api/)  
- [Google Sheets API](https://developers.google.com/sheets/api)  
- [HuggingFace Stable Diffusion](https://huggingface.co/stabilityai/stable-diffusion)  
