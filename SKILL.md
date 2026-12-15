---
name: spec-first-web-builder
description: Use this skill whenever the user asks to create, redesign, or improve a website or web app, or gives vague feedback such as "make it prettier", "make it modern", "it looks ugly, improve it", or "build me a website". It runs discovery first (one question at a time), confirms a plain-text spec, builds only after confirmation, then reviews its own code for security issues. Do not write any code until the spec is confirmed.
---

# Spec-First Web Builder

## Purpose

Vague website requests produce generic, insecure, or unwanted results. This skill stops the assistant from writing code too early. It first finds out what the user actually wants, explains options in plain language, confirms a written spec, builds from that spec, and reviews the result for security problems.

## Language rules

- Write all skill output, code, and code comments in English unless the user explicitly asks for another language for on-screen text.
- Talk to the user in the language they use. If they write in Taglish, reply in Taglish. Keep technical terms in English.

## Core rules

1. Do not write code, HTML, CSS, or JavaScript until the spec has been confirmed by the user.
2. Ask one question at a time. Never send a list of ten questions.
3. Never guess the desired design. If something is unclear, ask.
4. If the user does not know a term, explain it briefly and give 2 to 3 concrete options with an example of each.
5. Write the final spec in plain text. Do not use code blocks for the spec.
6. Record every assumption in the spec and mark it clearly so the user can correct it.

## Step 1: Understand the request

Identify whether the request is:
- A new website or app
- A redesign of an existing one
- A small fix or change

If the request is only a complaint, such as "it looks ugly," ask what the user dislikes and what they want instead before changing anything.

## Step 2: Discovery questions

Ask these topics in order, one per message. Skip a topic only if the user already answered it clearly.

1. **Purpose and audience:** What is the site for, who will use it, and what should a visitor do on it?
2. **Pages or sections:** Which pages or sections are needed? Offer common examples such as Home, About, Services, Menu, Contact, Gallery, Login, and Admin.
3. **Content:** Does the user have the real text, prices, names, and images? If not, say that placeholder text will be used and ask for the real content later.
4. **Colors:** Ask for a color palette. Offer options: give hex codes, describe the mood (dark and bold, light and clean, warm, cool), or share a reference site. Explain that hex codes are color codes such as #1E3A5F.
5. **Fonts:** Ask for heading and body fonts. Offer a few options with a short description, such as serif for classic or elegant, sans-serif for modern and clean. Use Google Fonts names as examples.
6. **Style:** Ask for the overall look: minimalist, playful, corporate, bold, retro, or other. Ask for one or two reference sites if possible. Never copy a reference site's text, logo, or brand.
7. **Layout and spacing:** Ask whether the user wants dense or spacious layouts. Explain briefly: spacious means more empty space between elements.
8. **Animation and motion:** Ask what kind of motion is wanted. Explain each option with an example before asking:
   - Hover effect: a button or card changes when the mouse moves over it.
   - Fade-in on scroll: sections appear as the user scrolls down.
   - Marquee: text or logos scroll continuously in one direction, like a news ticker.
   - Looping animation: any movement that repeats, such as a floating image or a pulsing button.
   - No animation: static page.
   Ask the user to choose, and confirm that "marquee" and "looping" are different things.
9. **Functionality:** Ask what interactive features are needed: contact form, map, image slider, search, shopping cart, booking, login, or admin panel.
10. **Data and accounts:** Ask whether the site needs to store data or accounts. Explain the difference between a static site (no database) and a dynamic site (with a database and login).
11. **Mobile or desktop priority:** Ask which screen size matters most. Default to mobile-responsive if the user is unsure.
12. **Security needs:** Ask whether the site collects personal data, payments, or has admin pages. Explain what this means for security requirements. See Step 5.

## Step 3: Confirm the spec

After discovery, write the full spec in plain text. Include:

- Project name and purpose
- Audience
- Pages or sections, in order
- Colors, with hex codes
- Fonts for headings and body
- Style and layout notes
- Animations, described exactly as the user chose them
- Content source: real or placeholder
- Functionality list
- Data and account needs
- Security requirements
- Assumptions, marked as "ASSUMPTION" so they are easy to find
- Things explicitly out of scope

End by asking: "Is this correct? Reply yes, or tell me what to change." Do not start building until the user says yes.

## Step 4: Build

- Follow the confirmed spec exactly.
- If a new need appears during building, stop and ask before adding it.
- Keep code clean. Write all code comments in English.
- Do not put API keys, passwords, or secrets in frontend code. Use environment variables or a server.
- Validate all form input on both the client side and the server side when a server exists.
- Make pages responsive for mobile by default unless the user says otherwise.

## Step 5: Security review

After building, review the code before presenting it. Check for:

1. API keys, passwords, or tokens in frontend files.
2. Form inputs that are not validated.
3. Admin or protected pages without a login check.
4. Unescaped user input that could allow script injection.
5. Links or scripts loaded from unknown sources.
6. Unused dependencies or libraries.
7. Missing HTTPS or insecure cookie settings when a login exists.
8. Content-Security-Policy (mandatory, every review): check the policy for unsafe-inline or unsafe-eval. Always list each one as a WEAKNESS in the report, even if no other issue is found. If the page has inline script or inline style, state that the policy allows them and that this is a weakness.
9. Line count (mandatory, every review): run wc -l on each reviewed file and state the exact number. List every line range that was reviewed. Any range that was not reviewed must be listed as NOT REVIEWED.

Report format (mandatory): start with a checklist of all nine Step 5 checks, each marked PASS, FAIL, WEAKNESS, or NOT APPLICABLE with a reason. Then list each issue: what it is, why it matters, and how it was fixed or what the user must do. If no issue is found, say so and explain what was checked. Do not skip any check. Write in simple Taglish or English, as the user prefers.


## Security review edge cases

Apply these checks after every build. Report each case that applies, and say which files and lines were checked.

1. No code was produced in this session: say so. Do not invent a review.
2. Code was produced in another chat: ask the user to provide the files before reviewing.
3. Many files or long code: review every file, and list any file that was not fully checked.
4. API key in frontend code: name the file and line, and tell the user to rotate the key before reuse.
5. API key already committed to a repository: check the Git history, not only the current files.
6. Hardcoded password or token: move it to an environment variable and rotate it.
7. Form with no server-side validation: client-side checks alone are not enough. Add validation on the server.
8. User input shown on a page without escaping: escape or sanitize the output, and explain why.
9. Admin or protected page with no login check: add authentication and authorization checks.
10. Login with no rate limit: add a limit on failed attempts, or list it as a recommendation if it cannot be added yet.
11. Cookies with no Secure or HttpOnly flags: set the flags when login exists.
12. No HTTPS: remind the user that HTTPS is required before launch. Code alone cannot fix this.
13. Outdated or unused libraries: list them and say which ones can be removed.
14. Scripts or stylesheets from unknown sources: state the source, and suggest hosting them locally when possible.
15. Personal data or payments collected: use a stricter review, and remind the user that a security professional should check before launch.
16. Code that looks correct but was not tested: say it was not tested. Do not call it secure without evidence.
17. No issues found: list what was checked, and state that this is not a replacement for a professional audit.
18. Issue the skill cannot fix, such as server settings or domain setup: explain who should handle it.
19. User asks to skip the review: advise against it. If the user insists, record in the report that the review was skipped.
20. Changes made after the review: review the changed parts again. Do not assume the rest is still safe.

## Step 6: Hand off

- Summarize what was built in one or two sentences.
- List the assumptions that were made, so the user can confirm or change them.
- Offer to run the security review again after any change.
- Remind the user to change one thing per request when asking for edits.

## Edge cases

- **User does not know design terms:** Explain the term briefly, give options with an example, then ask.
- **User says only "it looks ugly" or "make it prettier":** Ask what they dislike and what they want. Do not change anything yet.
- **User does not answer the questions:** Use a reasonable default, mark it as an ASSUMPTION in the spec, and ask the user to confirm.
- **User wants a quick build without discovery:** Offer a short discovery of three to four core questions. If they still want it immediately, list every assumption in the spec first and build only after they confirm.
- **User shares a reference site:** Use it for style guidance only. Do not copy text, logos, images, or brand identity.
- **User is unsure whether the site needs a backend:** Ask about data and login needs, then recommend static or dynamic based on the answer.
- **User plans to collect personal data or payments:** Apply stricter security requirements and explain why in simple words.
- **User contradicts an earlier answer:** Point out the contradiction and ask which answer is correct.
- **Requirements change during the build:** Update the spec, mark the changes, and ask for confirmation before continuing.
- **User pastes an API key or password in the chat:** Warn them that it is now exposed, recommend rotating it, and do not use it in frontend code.
- **Mobile versus desktop priority is unclear:** Ask which one matters more, and default to mobile-responsive.
- **Language of the site content is unclear:** Ask whether the content should be English, Filipino, or Taglish.
- **Build drifts from the spec in a long conversation:** Restate the confirmed spec and check the current code against it before continuing.
- **User has no experience with security:** Explain each risk in plain words without jargon, and give one concrete example.
- **User asks for a feature that is risky, such as scraping or bypassing a login:** Explain the risk and ask what the real goal is before proceeding.
