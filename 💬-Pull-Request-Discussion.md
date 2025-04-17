👤 Ritesh Adhikari (Front-End Developer)
Hey team, I’ve added the task filtering and search functionality to the front-end along with UI enhancements. The task list now filters dynamically by status and priority. Also added a search bar that supports real-time search. Let me know if any tweaks are needed.

📌 Changed Files:

client/src/components/TaskList.jsx

client/src/components/SearchBar.jsx

client/src/styles.css

👤 Summeet Pokhrel (DevOps Engineer)
Looks great, Ritesh! I tested the UI in the latest Vercel preview — smooth experience overall. I’ve also pushed an update to the GitHub Actions workflow to run lint checks and build both the React front-end and Node.js backend before Vercel deploys.

🛠️ Changes in .github/workflows/ci.yml.

✅ CI pipeline tested and working on latest push.

👤 Suman Niraula (Back-End Developer)
Just reviewed the integration. Backend API requests for filtering and search are handled well. Good use of Axios in TaskList.jsx.

🔍 Suggestion: Could we debounce the search input to reduce API calls on every keystroke?

👤 Riken Maharjan (Scrum Master)
Awesome progress, everyone. I’ve added this feature to the sprint demo checklist. Let’s make sure it’s thoroughly tested before we mark it done. Ritesh, could you please add a loading spinner for the search/filter responses?

👤 Birajan Thapa (Product Owner)
I checked the latest version on Vercel — the UX improvements are great. The search and filter are intuitive. Just a minor suggestion: can we show a “no results found” message when the filter returns empty?

📌 Once that’s done, I’m happy to approve and merge this PR.

👤 Ritesh Adhikari
Thanks for the feedback! ✅ Added:

A loading spinner during search

Debounced search input

“No results found” message

All changes pushed. Ready for final review 💪

👤 Summeet Pokhrel
Re-ran the CI — ✅ All checks passed. Great job, team. Approving from DevOps side.

👤 Birajan Thapa
✅ Feature meets business goals. Approving from Product side.

👤 Riken Maharjan
Sprint checklist updated. Merging now 🚀

✅ PR Merged