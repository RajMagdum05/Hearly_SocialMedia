# Hearly website: design requirements and notes

**Status:** living notepad. Not a final spec. Tick boxes, fill `[FILL]` / `[DECIDE]`, and add notes as you go.
**Last updated:** 2026-12-17

Same rules as the social folder apply: `05_Approved_Product_Info/PRODUCT_FACTS.md` is the source of truth for what the site may claim. If this doc and PRODUCT_FACTS disagree, PRODUCT_FACTS wins.

---

## 1. What the site is for
| | Item | Notes |
|---|---|---|
| [ ] | **Main job of the site** | Suggested: get Windows students to **request a beta invite**. Everything else supports that one button. `[DECIDE]` |
| [ ] | **One-line pitch** (hero headline) | Approved one-liner today: "Missed a step? Press Alt+X and ask." |
| [ ] | **Sub-line** | "Hearly helps you understand what you missed while watching a lecture on your laptop." (approved) |
| [ ] | **Primary button text** | e.g. "Request an invite" or "Join the waitlist". Wording is still `[CONFIRM]` in PRODUCT_FACTS. |
| [ ] | **Secondary action** | e.g. "Watch the 30-second demo" (scrolls to video) |
| [ ] | What counts as success | e.g. signups per week, demo video plays `[FILL]` |

## 2. Who it's for
- Students watching recorded or online lectures (university, exam prep, MOOCs)
- Self-learners following YouTube tutorials and online courses
- On a **Windows laptop**

Not yet: Mac, phone, teachers, companies. The site should say "Windows" clearly so Mac visitors aren't misled.
- [ ] Do coding tutorials and meetings get a mention (the carousel draft has them)? `[DECIDE]`

## 3. Pages (v1)
Keep v1 small. One strong landing page beats five thin ones.

| | Page | Needed for launch? | Notes |
|---|---|---|---|
| [ ] | **Home / landing** (one long scrolling page) | Yes | All sections in part 4 |
| [ ] | **Privacy policy** | Yes, if the site collects emails | Needs approved privacy wording (still TBD) |
| [ ] | **Terms** | Probably | `[DECIDE]` |
| [ ] | **Thank-you page** after signup | Yes | "You're on the list" + what happens next + follow on Instagram |
| [ ] | Download page | Later (when beta opens) | Windows installer link, system requirements |
| [ ] | FAQ | Can live on the home page for v1 | |
| [ ] | Blog / changelog | Later | |
| [ ] | Press kit (logo, screenshots, one-liner) | Later | Can reuse `02_Brand/` |

## 4. Home page sections and the content each one needs
| # | Section | What it shows | Content needed | Have it? |
|---|---|---|---|---|
| 1 | **Hero** | Headline, sub-line, invite button, Windows badge, product visual | Final headline, hero visual (real screenshot or short loop of the capsule over a lecture) | [ ] |
| 2 | **The moment** | "You're 40 minutes into a lecture, you miss one step…" | 2–3 short lines + one still of a lecture board | [ ] |
| 3 | **How it works** | 3 steps: Missed a step → press **Alt+X** and ask → get it explained step by step | 3 short labels + 3 visuals or icons | [ ] |
| 4 | **Demo video** | Real hero clip (15–30 s), muted autoplay loop + play with sound | Hero clip from `04_Demo_Footage/Approved_To_Post/` | [ ] |
| 5 | **The notepad answer** | How Hearly's step-by-step answer looks (see part 6) | Real screenshots of the notepad | [ ] |
| 6 | **Where it helps** | Lectures (main), plus maybe coding tutorials, physics, Excel | Which subjects to show `[DECIDE]` | [ ] |
| 7 | **Coming soon** (optional) | On-screen highlights / drawings, labelled **in development** | Only if you decide to tease it | [ ] |
| 8 | **Privacy in one line** | What Hearly uses (screen? audio?) and whether anything is stored | Approved sentence (TBD) | [ ] |
| 9 | **FAQ** | Which Windows? Is it free? When does beta open? Mac? | Answers from PRODUCT_FACTS | [ ] |
| 10 | **Final call to action** | Repeat the invite button | | [ ] |
| 11 | **Footer** | Logo, Instagram / LinkedIn / X links, contact email, privacy, © year | Handles and email from `06_Accounts_and_Links/LINKS.md` | [ ] |

## 5. Brand and visual design
| | Item | Current answer | Open |
|---|---|---|---|
| [x] | **Look** | Dark, minimal, calm. Feels like it belongs next to the app. | |
| [x] | **Finish** | **Matte and crisp.** No glossy, glow, gradient or 3D/shiny styling (your preference from the logo redesign). | |
| [x] | **Background** | `#0B0D0C` (app theme). Raised cards `#1C201F`, hover `#242927`. | Logo tile is `#0B0C0B`; close enough, or unify? `[DECIDE]` |
| [x] | **Accent** | Lime `#C5F04A`, **one lime thing per screen** (usually the button). Text on lime `#10140A`. | |
| [x] | **Text colours** | Primary `#F2F4F1`, secondary `#A6ADA8`, small print `#6E756F` | |
| [x] | **Borders** | Hairlines, white at ~8% opacity | |
| [ ] | **Amber** `#FFB23E` | Only to mark "the moment you missed" (as in the reels) | Use on site? `[DECIDE]` |
| [x] | **Logo** | Flat near-black squircle tile with the solid lime 5-bar "Signal H" mark (2026-12-15 redesign). Clear space ≥ one bar width. No recolour, stretch or shadow. | `02_Brand/Logo/Source/` still has the **older** mark (outer bars at 45%). Copy the new SVGs/PNGs in from `Hearly-For-Windows\branding\hearly-logo`. |
| [ ] | **Favicon** | Use the new `hearly.ico` / 16–64 px PNGs from the same folder | |
| [ ] | **Web font** | Segoe UI Variable is **not licensed** for web use off Windows. Suggest **Inter** (already used in the reel and carousel drafts) or Geist. | Pick one `[DECIDE]`: **[WEB FONT: ___]** |
| [ ] | **Light version** | Not defined yet. Not needed for a dark site. | Later |
| [ ] | **Motion** | Subtle only: fade/rise on scroll, the 5-bar mark can "listen" (bars move) in the hero. Respect "reduce motion". | How much? `[DECIDE]` |
| [ ] | **Sound** | Off by default. Demo video plays muted until clicked. | |
| [ ] | **Illustrations / icons** | Simple line icons, one weight. No stock photos of smiling students. | |

## 6. Notepad things (the answer view)
The notepad is where Hearly shows its step-by-step answer, and it's the best "proof" visual for the site. To design this section well we need:

| | What | Notes |
|---|---|---|
| [ ] | 3–5 **real screenshots** of the notepad with a real answer (one per subject if possible) | Clean desktop, no personal tabs. 2x resolution for sharp web images. |
| [ ] | One **short screen recording** (5–10 s) of the notepad filling in, step by step | Loops silently on the site |
| [ ] | Confirm what's **Live** in the notepad today vs the concept animation (Hearly-Animation-Engine scenes) | The reels and carousel use concept frames tagged "CONCEPT PREVIEW". On the website, concept visuals need the same tag or your OK. |
| [ ] | Notepad's **look**: paper/handwritten feel or clean digital card? | Must still feel matte and dark-first. `[DECIDE]` |
| [ ] | Example question + answer text to show | e.g. "How did the teacher get from this line to the next?" + 3 steps. Must be a real output, not written by hand. |
| [ ] | Follow-up question example ("Wait, why can't -3 just join?") | Only if follow-up questions are Live |
| [ ] | History page screenshot | Only if History is Live and worth showing |

## 7. Assets checklist (drop files in `10_Website/Assets/`)
| | Asset | Size / format | Source |
|---|---|---|---|
| [ ] | New logo: mark + lockup | SVG + PNG | `Hearly-For-Windows\branding\hearly-logo` |
| [ ] | Favicon set | .ico + 16/32/48/180/512 PNG | same |
| [ ] | Social share image (Open Graph) | 1200×630 PNG, dark, logo + one line | to make |
| [ ] | Hero visual | 2x PNG/WebP, or short MP4/WebM loop | to make from real footage |
| [ ] | Demo video | MP4 (H.264) + WebM, 1080p, with poster image, captions file | `04_Demo_Footage/Approved_To_Post/` |
| [ ] | Notepad screenshots | 2x PNG/WebP | see part 6 |
| [ ] | Lecture footage you have the rights to | | Own recording or open-licence course only |
| [ ] | UI sounds (optional) | | `sounds/hearly-click.wav`, `hearly-pop.mp3` |

## 8. Technical requirements
| | Requirement | Notes |
|---|---|---|
| [ ] | **Responsive**: phone, tablet, laptop, wide screen | Many visitors will come from Instagram on a phone, even though the app is Windows-only. Phone visitors should still be able to sign up ("send me the link"). |
| [ ] | **Fast**: loads in under ~2 s on mobile | Compress images (WebP/AVIF), lazy-load video, self-host the font |
| [ ] | **Accessible** | Good contrast (lime on near-black passes), alt text, keyboard navigation, captions on the video, reduced-motion support |
| [ ] | **SEO basics** | Page title, meta description, Open Graph + X card image, sitemap, `robots.txt` |
| [ ] | **Signup form** | Email only (maybe "what do you study?"). Where do emails go? `[DECIDE]` e.g. Google Form, Tally, Mailchimp, or a small backend. Spam protection. |
| [ ] | **Confirmation email** | "You're on the list" `[DECIDE]` |
| [ ] | **Analytics** | Privacy-friendly (e.g. Plausible / Vercel / Netlify analytics). Cookie banner only if using tracking cookies. |
| [ ] | **Domain** | `[FILL]` e.g. hearly.app / gethearly.com. Check what's available. |
| [ ] | **Hosting** | Suggest a static host (Vercel or Netlify). `[DECIDE]` |
| [ ] | **Built with** | Plain HTML/CSS, or a framework (Next.js / Astro). `[DECIDE]` |
| [ ] | **Contact email** on the site | `[FILL]` (also blank in LINKS.md) |
| [ ] | **Later:** download link + Windows version check | When beta opens |

## 9. What the site must not say (from PRODUCT_FACTS)
- Don't show on-screen highlights, drawings or animations as working. They're **in development**: "we're building" / "coming soon" only.
- No made-up numbers, prices, "free", user counts, accuracy or speed claims.
- No launch date or signup link until confirmed. (The drafts say "Windows beta, 23 Dec"; that is still waiting for your OK.)
- No overclaims: "never miss anything", "always right", "revolutionary".
- No comparisons with ChatGPT, YouTube, Otter etc. without your OK.
- Nothing about what's recorded or stored until the privacy sentence is approved.
- Voice isolation (old product): not on the site, or at most one "where we started" line.

## 10. Decisions only you can make
| | Decision |
|---|---|
| [ ] | Main goal and button wording (invite vs waitlist) |
| [ ] | Domain name |
| [ ] | Beta date to show (23 Dec?) or no date |
| [ ] | Which features are Live (fill the `[CONFIRM]`s in PRODUCT_FACTS first) |
| [ ] | What "lecture context" means in one plain sentence (screen, audio, both? stored?) |
| [ ] | Approved privacy sentence |
| [ ] | Price / free status, or leave it off |
| [ ] | Tease the visual engine on the site or not |
| [ ] | Founder face/story on the site ("why we built it") or not |
| [ ] | Web font |
| [ ] | Where signup emails are stored |
| [ ] | Supported Windows versions (10 and 11, or 11 only) |

## 11. References
Drop screenshots in `10_Website/References/Liked/` and `Avoid/` with one line each on why.
| | What | Why |
|---|---|---|
| [ ] | 3–5 sites you like the feel of | [FILL] |
| [ ] | 2–3 sites you don't want to look like | [FILL] |

## 12. Notes
- [add anything here]
