# ប្រព័ន្ធគ្រប់គ្រងទិន្នន័យ តារាង ១៥ បូក ៥ (GitHub Pages PWA)

កម្មវិធី Web App / PWA សម្រាប់គ្រប់គ្រងទិន្នន័យ **តារាង ១៥ បូក ៥** (អនុវិទ្យាល័យសូទិព្វ — ថ្នាក់ទី 9B) ភ្ជាប់ផ្ទាល់ជាមួយ Google Sheet តាមរយៈ Google Apps Script។

## រចនាសម្ព័ន្ធឯកសារក្នុង Repository

- `index.html` — កម្មវិធីមេ (PWA) ទាំង ៧ ផ្ទាំង
- `manifest.json` — កំណត់ឈ្មោះ Icon និងរបៀបបើកពេញអេក្រង់ដូច App
- `sw.js` — Service Worker សម្រាប់បើកប្រើពេលគ្មានអ៊ីនធឺណិត (Offline Shell)
- `icons/` — រូបតំណាង App (`192x192`, `512x512`, `maskable`)
- `Code.gs` — កូដ Google Apps Script *(យកទៅដាក់ក្នុង Google Sheet មិនមែនដំណើរការលើ GitHub ទេ)*
- `.nojekyll` — ឱ្យ GitHub Pages បង្ហាញឯកសារទាំងអស់ដោយត្រឹមត្រូវ

## របៀបដាក់លើ GitHub Pages (ឥតគិតថ្លៃ)

1. បង្កើត Repository ថ្មីលើ [GitHub](https://github.com/new) (ឧ. `table-15-plus-5`) ជ្រើស **Public**។
2. ចុច **uploading an existing file** រួចអូសឯកសារទាំងអស់ពីថតនេះ (លើកលែង `Code.gs` ក៏បាន) ដាក់ចូល រួចចុច **Commit changes**។
3. ចូល **Settings** → **Pages** → ត្រង់ **Build and deployment** ជ្រើស **Deploy from a branch** → Branch: `main` / `/ (root)` → **Save**។
4. រង់ចាំ 1–2 នាទី អ្នកនឹងទទួលបានតំណភ្ជាប់ `https://<username>.github.io/<repo-name>/`។

## របៀបភ្ជាប់ Google Sheet

1. បើក Google Sheet **«តារាង១៥ បូក ៥»** → **Extensions** → **Apps Script**។
2. លុបកូដចាស់ក្នុង `Code.gs` ចោល រួចចម្លងកូដពីឯកសារ `Code.gs` ដាក់ចូលហើយចុច **Save**។
3. ចុច **Deploy** → **New deployment** → ជ្រើស **Web app** (Execute as: **Me**, Who has access: **Anyone**) → **Deploy**។
4. បើកកម្មវិធីលើ GitHub Pages → ចុច **⚙ ភ្ជាប់ Sheet** → Paste **Web app URL** (`/exec`) → **រក្សាទុក URL** → **⬇ ទាញពី Sheet**។

## ឯកជនភាព និងសុវត្ថិភាព

- ឯកសារ `index.html` នេះ **មិនបានបញ្ចូលឈ្មោះ អត្តលេខ ឬពិន្ទុសិស្សពិត** ជាប់ក្នុង GitHub ទេ ដើម្បីការពារព័ត៌មានសិស្សលើ Repository សាធារណៈ។
- **កុំបិទភ្ជាប់ Web App URL** របស់ Google Apps Script ចូលក្នុងកូដ GitHub ឱ្យសោះ។ កម្មវិធីរក្សាទុក URL នេះតែក្នុង Browser របស់អ្នក (`localStorage`) ប៉ុណ្ណោះ។
