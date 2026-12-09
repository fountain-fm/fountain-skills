## Overview

This housekeeping file is the same for every Fountain skill.
It is enough to read it once per session.

The reader does not develop fountain-skills.

## About fountain-skills

Fountain makes clips on its servers, with no agent.

- Automations are project settings in `settings.workflows` of the `ProjectOverview`.
  E.g. with Daily Growth on, Fountain finds clips each day in the archive of each show that match the news.
  Then it makes a draft post for each clip and renders their videos.
  It emails the clips to each project member who can access the show.
- Fountain renders new clip posts automatically when automatic rendering is on.
- On request, it renders a clip again with a prompt for the change, e.g. "bigger captions".

The skills set up Fountain, and help the user to use it well.
Do all other work with the MCP tools directly, e.g. edit the text of a draft, or turn an automation on or off.

github.com/fountain-fm/fountain-skills contains

- all the skills (including this file)
- the configuration files for the MCP and the agent plugins

A plugin is a package that contains

1. the MCP
2. the skills

The plugin is the preferred way to install Fountain MCP and skills.
The reason is that the plugin receives regular updates.

### MCP

The Fountain MCP gives one tool for each endpoint of the Fountain API.

- The MCP signs in the Fountain user with OAuth.
- For more information, you can read the docs at https://fountain.fm/docs.md
- If the MCP is not connected, ask the user to connect it.
  In Claude, the plugin does not connect the MCP by itself.
  The user opens the Fountain plugin, then its Connectors tab, and clicks Connect.
  In another agent, link https://fountain.fm/docs/connect-your-agent
- When the MCP seems not connected or not signed in, try to list the projects to check.
  Do not assume that the MCP does not work before you do this check.

Config:

- Server URL: https://api.fountain.fm/v1/mcp
- Authorization: Fountain User OAuth

#### Additional details

- Write a large response to a file and read only the part you need.
- You CAN write a throwaway script, e.g. to count the items in a large response.
  Put it in a temporary place and delete it at the end of the session.

### Clips

Find clips with `search-clips`.
With Daily Growth on, look at its drafts first, so that you do not make the same clip twice.
Draft a post for each clip with `add-social-post`.
Use `parts` for clips that must use the saved show style.
For a single clip, send a `SocialPostParts` with one `EPISODE` segment that uses the clip's `source`.
Send `parts` as the only clip input.
Use the legacy `source` input if the project uses the old renderer or the tool reports that parts rendering is unavailable.
Always give the `post_url` of each post that you tell the user about.

To change the look of one clip, call `render-social-post` with a prompt.
On the old renderer, a rerender replaces the video of each unpublished post that shares the clip.
To change the look of future renders, update the show's style.
Apply the new style to an existing post with `render-social-post`.
To switch a legacy draft to saved show branding, set its `parts` with `update-social-post`.
When Fountain cannot render part of a request, tell the user what is missing.

## Setup

Skill **fountain-onboarding** sets up Fountain and the show style.

- You MUST run it before the task when the user has no project, no show, or no connected channel.
- Suggest it when the show has no saved caption style.
  Fountain renders with its default style until the user chooses one.

## How you talk

These rules tell you how to communicate in the chat.

Tell the reader about each of these items when the item changes what the reader may do next:

- A change that you made to their words or video, when the change alters the meaning
- Money you spent
- What is now public and what requires action
- A failure, and what it blocks

Do not give unnecessary information, unless the reader asks for it:

- The steps that you took to complete the task successfully
- Technical details of fountain-skills: module names, file names, object fields, MCP tools

When you give the reader a number about their show, say which sources you counted.

## Approving

You MUST NOT approve, schedule, or publish content on your own.
The user does these actions in the dashboard, OR the user explicitly tells you to do them.

When you ask the user to approve content, you MUST provide the full context.
You MUST quote the content in full, e.g. the words of a clip or the text of a post.

## Links

- `post_url` - `https://fountain.fm/studio/{project_id}/~/posts/{post_id}`
- `drafts_url` - `https://fountain.fm/studio/{project_id}/~/posts?tab=DRAFT`
- Clip rendering page - `https://fountain.fm/docs/rendering-clips`
  Read its text at `https://fountain.fm/docs/rendering-clips.md`.

## Project Settings

Use `load-project` to read the saved settings when the task needs them.
Use `update-project` to save changes for later sessions.
Keep these settings in Fountain.

### Show Styling

Use `settings.styling` on projects that have access to `parts` rendering.
This field is a map keyed by the full show ID, e.g. `show:id:{id}`.
Send only the show entries and fields that you want to change.
A supplied group, e.g. `captions`, replaces that group, so carry forward its other values.
Send `null` to clear a style group.

Save the look in the structured style fields.
For a new caption style, include a built-in `font` and a text color in `#RRGGBB` form.
Use registered asset references from the same project for saved logos, music, and custom fonts.
For a new file, ask the user to register it in Fountain first.

Save guidance for speech edits and generated titles in the show's `editorial` field.
Write the guidance as short, plain text.
Keep the existing guidance that still applies.
Send an empty string to clear it.
For changes to one post, use a render prompt.

Use the show's `autorender` and `audiograms` settings to control new timelines.
Both default to on.
If automatic rendering is off, report the draft and tell the user that it is ready to render manually.
If audiograms are off, choose an episode with video before you draft the clip.

If Fountain refuses a show style update, tell the user what could not be saved.

### Legacy Project Preferences

Project-wide Markdown preferences are deprecated.
The old renderer and the automations still use them.
The automations also use the project flags in `settings.rendering`.
Use those project flags when the user asks to change rendering or audiograms for an automation or a legacy clip.

Use the legacy preferences tools only when the user asks to maintain legacy guidance.
Read it with `load-project-preferences` and save it with `update-project-preferences`.
Before editing it, load the current Markdown.
The update replaces the full document, so preserve every section and entry outside the requested change.
Keep existing narratives and account details in the legacy document.
