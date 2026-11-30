DIGI-DICTATION - complete code (index.html, no dependencies)
RUN: open index.html in a browser, or upload to a static host (GitHub Pages, Netlify).

STUDENT ACCOUNTS (zip/standalone): name + section + PIN, stored in this browser only.
  Several students can share one computer; the leaderboard shows accounts on that device.
  For a class-wide leaderboard across devices, use the published claude.ai version
  (students signed in and invited as Contributors) or connect your own backend
  (Firebase/Supabase) in save(), rank() and lbRows().
LEADERBOARD RANKING: highest score; tie -> shortest time; tie -> earliest finish.
ADMIN: "Admin Login" on the home page (first time: create a password).
  Edit the 10-word bank, attach audio/image per word, set points/attempts/timer, reset leaderboard.
