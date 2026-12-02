# DealRail – Origination OS by Serial Exit

A single-file web app to run Serial Exit's deal origination: referral pipeline, lead scouting, partner tracking, LinkedIn outreach and bulk email.

## Features
- **Pipeline:** 7-stage board (reach lawyers/CAs → referral → file taken → banker → one-pager → meetings → closed), filter by Debt, AIF, M&A.
- **Scout:** lead inbox for posts where someone needs funding, wants to sell, or an investor is looking. One-click LinkedIn (past month) and Google searches.
- **Partners:** tracks CA/lawyer referrals and the 10% scout share.
- **LinkedIn:** 4-message outreach sequence and reply-rate counters.
- **Mailer:** upload Excel/CSV, merge `{Column}` placeholders, open Gmail drafts, or generate a Google Apps Script for automatic sending.

## Run locally
Open `index.html` in a browser. No build step.

## Deploy on GitHub Pages
1. Create a repo and upload these files.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Your app goes live at `https://<username>.github.io/<repo>/`.

## Notes
- Data is saved in the browser (localStorage) only. Clearing site data erases it.
- The Mailer reads Excel with SheetJS from cdnjs, so it needs an internet connection.
- Email sending uses your own Gmail via Apps Script. Consumer Gmail allows about 100 emails/day.
