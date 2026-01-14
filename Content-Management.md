# Decap CMS Editor Guide

This guide is for non-technical editors. It explains how to add or edit content in each Decap CMS collection and highlights which fields are required vs optional.

## Before you start

- Log in to the CMS (ask an admin for the URL and access).

## Editorial Workflow (Draft → Review → Publish)

This site uses the **editorial workflow**, which adds a review step before content goes live.

How it works
- **Save** creates a draft entry.
- **Workflow** shows the status of your drafts.
- Entries move through **Draft**, **In Review**, and **Ready**.
- Only **Publish** makes content live.

Tips
- Use **Save** if you are not ready for review.
- Use **Submit for review** when you want someone else to check your content.
- Use **Publish** only when the content is approved.

## Collection: Announcements

Use for short updates/news items.

Steps
1. In the left sidebar, click **Announcements**.
2. Click **New Announcements**.
3. Fill in the fields:
   - **Title** (required): Short headline.
   - **Created** (required, auto-filled): Change only if needed.
   - **Body** (required): The announcement text.
4. Click **Save** (draft) or **Publish**.

## Collection: Media Gallery

Use for videos in the media gallery.

Steps
1. Click **Media Gallery**.
2. Click **New Media Gallery**.
3. Fill in the fields:
   - **Title** (required)
   - **Created** (required, auto-filled)
   - **Vimeo ID** (required): The numeric ID from the Vimeo URL.
   - **Thumbnail** (required): Upload an image.
   - **Description** (optional): Short teaser for the card.
   - **Thumbnail Alt Text** (optional): Accessibility text.
   - **Video Caption** (optional)
   - **Aspect Ratio** (optional, default 16/9)
   - **Autoplay / Muted / Loop / Plays Inline** (optional)
   - **Body** (optional): Longer description.
4. Click **Save** or **Publish**.

## Collection: Pages (Nested Pages)

Use for most site pages. This collection is nested, so you can create sections and pages inside sections.

### Create a new top-level page

1. Click **Pages**.
2. Click **New Pages**.
3. In the **Path** field, enter a path like `about-us` or `reports`.
4. Fill in fields:
   - **Title** (required)
   - **Body** (required)
   - **Permalink** (optional): Use only if you need a custom URL.
   - **Redirect From** (optional): Add old URLs to redirect.
   - **Lead** (optional): Short summary shown under the heading on some layouts.
   - **Eleventy Navigation** (optional but important for the sidebar):
     - **Key** (required to show in navigation): A unique ID, usually matches the folder name.
     - **Parent** (optional): The parent key if this is a child page.
     - **Title** (optional): Overrides the sidebar label.
     - **Order** (optional): Lower numbers appear first.
5. Click **Save** or **Publish**.

### Create a new page inside a section

1. Click **Pages**.
2. Click the section in the left sidebar (for example, **About Us**).
3. Click **New Pages**.
4. In **Path**, use the section path plus a slug, for example: `about-us/history`.
5. Fill in the fields as above.

### Create or edit a section landing page

Section landing pages use a special index file name so the section shows correctly in the nested list.

1. Click **Pages**.
2. Click **New Pages**.
3. In **Path**, use the section path and `_index`:
   - Example: `about-us/_index`
4. Fill in **Title**, **Body**, and **Eleventy Navigation**.
   - **Key** should match the section path (example: `about-us`).
   - **Parent** should match the parent section key (example: `home`).
5. Click **Save** or **Publish**.

## Collection: Single Pages → Council Members

Use for the Council Members page.

Steps
1. Click **Single Pages**.
2. Click **Council Members**.
3. Add or edit **Members**:
   - **Name** (required)
   - **Agency** (required)
   - **Title** (required)
   - **Photo** (optional)
   - **Delegates** (optional list)
     - **Type** (required): Designee, Representative, or Alternate.
     - **Name** (required)
     - **Agency** (optional)
     - **Title** (optional)
4. Click **Save** or **Publish**.

## Tips for Pages and Navigation

- Use simple, lowercase paths with hyphens (example: `our-work/annual-reports`).
- The **Eleventy Navigation** settings control the sidebar label and order.
- If the sidebar label is wrong, set **Eleventy Navigation → Title** to override it.
