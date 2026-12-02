# AI/ML Interview Trainer

Multiple-choice practice for AI and ML engineering interviews: 196 questions covering ML fundamentals, math and statistics, deep learning, LLM architecture, RAG, agents, MLOps, data engineering, Python, APIs, cloud deployment, SQL, scenario questions and behavioral prep. After every answer you see why the right option is right and why each wrong option is wrong, plus a pointer to where the topic is covered in the AI/ML Interview Study Guide (in-depth edition).

It is a static site with no build step and no dependencies, so GitHub Pages can host it as-is.

**Live site:** https://tattoosbyhannah-cmyk.github.io/interviewprep/ (once GitHub Pages is turned on in Settings → Pages).

## Features

- **Practice mode:** after each question, every option shows its own explanation: why the right answer is right and why each wrong answer is wrong.
- **Exam mode:** answer everything first, then review your results.
- **Weak spots:** questions you have missed, or answer correctly less than 60% of the time.
- Pick any mix of the 17 topics, and sessions of 10, 20, 40 or all questions.
- Questions and answer options are shuffled every session.
- A results page with a per-topic breakdown and a full review: for each missed question, why your answer was wrong, why the right answer is right and why the other options are wrong. Questions you got right are listed with their explanations too. A button retries just the ones you missed.
- Progress is saved in your browser (localStorage), so each topic shows how often you have answered its questions correctly. Use "Reset saved progress" on the home screen to clear it.
- Keyboard shortcuts (1–4 or A–D to answer, Enter to continue), light and dark themes, and a layout that works on phones.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The app: layout, styles and logic in one file |
| `questions.js` | The question bank |
| `README.md` | This file |

## Try it locally

Download the folder and double-click `index.html`. It runs straight from your computer; no server is needed. Keep `index.html` and `questions.js` in the same folder.

## Deploy on GitHub Pages

### Using the GitHub website

1. Sign in to GitHub and create a new repository (this one is `interviewprep`). On a free account, make it **public**; GitHub Pages for private repositories needs a paid plan.
2. On the repository page, choose **Add file → Upload files**, drag in `index.html`, `questions.js` and `README.md`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the **main** branch and the **/ (root)** folder, then click **Save**.
4. After a minute or two the site is live at `https://tattoosbyhannah-cmyk.github.io/interviewprep/`. The address also appears at the top of the Pages settings screen.

### Using the command line

```bash
cd interviewprep
git init
git add index.html questions.js README.md
git commit -m "Add AI/ML interview trainer"
git branch -M main
git remote add origin https://github.com/tattoosbyhannah-cmyk/interviewprep.git
git push -u origin main
```

Then turn on Pages as in step 3 above. With the GitHub CLI installed you can do it from the terminal instead:

```bash
gh api repos/tattoosbyhannah-cmyk/interviewprep/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

Every later push to `main` updates the live site automatically.

## Add or edit questions

Open `questions.js`. Each question looks like this:

```js
{
 "id": "q25",
 "s": "llmapp",
 "ref": "Q25, P27",
 "q": "A query has 4 relevant documents and 1 of them appears in the top k. What are recall@k and hit rate@k?",
 "o": ["Recall 0.25, hit rate 1", "Recall 1, hit rate 0.25", "Recall 0.25, hit rate 0.25", "Recall 1, hit rate 1"],
 "w": [
  "Recall@k = relevant items found in the top k / all relevant items = 1/4 = 0.25. Hit rate@k is 1 if at least one relevant item appears, and one does.",
  "This swaps the two metrics. Recall counts the share of all 4 relevant items found (1 of 4); hit rate only asks whether any were found.",
  "Hit rate is a yes/no measure per query: any relevant item in the top k scores 1, not 0.25.",
  "Recall of 1 would need all 4 relevant documents in the top k. Only 1 appeared."
 ],
 "e": "Recall@k is the share of all relevant items retrieved. Hit rate@k is 1 if any relevant item appears."
}
```

- `id`: any unique short name.
- `s`: the topic key, one of the `key` values listed in `TRAINER_SECTIONS` at the top of the file.
- `ref`: where the topic is covered in the in-depth guide.
- `q`: the question. Add an optional `"code"` field to show a code block under it.
- `o`: exactly four options. **Put the correct answer first**; the app shuffles the order for you.
- `w`: four explanations in the same order as `o`: first why the correct answer is right, then why each wrong option is wrong.
- `e`: the key point to remember, shown after the explanations.

Keep the wrong options about as long and as specific as the right one, so the answer cannot be guessed from its length.

## Privacy

Everything runs in the browser. Saved progress stays in the browser on the device you practice on; nothing is sent anywhere. Progress does not sync between devices.
