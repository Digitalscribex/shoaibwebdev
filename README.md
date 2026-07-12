# Muhammad Shoaib Ur Rehman — Portfolio

Ye aapka portfolio website hai, deploy karne ke liye ready. Neeche instructions parh lein.

## 📁 Folder Structure

```
portfolio/
├── index.html              ← Main website file (as-is design)
├── assets/
│   ├── img/                ← Saari images yahan hain (abhi placeholders hain)
│   └── resources/
│       ├── CV/              ← Apni CV (PDF) yahan daalein
│       └── certificates/     ← High-quality certificate scans yahan rakh sakte hain (backup)
```

## 🖼️ Images Replace Karna (ZARURI)

`assets/img/` folder mein maine placeholder images bana di hain taake site kabhi bhi
broken na dikhe. Aapko sirf apni asal images inhi naamon se replace karni hain
(same filename, same folder):

- `profile-img.png` — Sidebar profile photo (circle)
- `p1.png` — About Me section wali photo
- `favicon.png` — Browser tab icon
- `cet1.png`, `cet2.png`, `cet3.png`, `cet5.png`, `cet6.png`, `cet7.png`, `cert8.png`, `cert9.png` — Professional Certificates
- `cs shot.png` — Cybersecurity Certificate screenshot
- `lor.png` — Letter of Recommendation
- `tkd.png`, `tkd1.png` — Taekwondo Awards
- `glosix-certificate.png` — Glosix .NET Internship Certificate (`.NET Dev` section)

Bas purani placeholder image ko delete karke apni real image ka wahi naam rakh dein
(jaise `profile-img.png`), file usi jagah paste kar dein — website automatically nayi
image dikha degi.

## 📄 CV Add Karna (ZARURI — Buttons Already Linked Hain)

Hero section ke "1-Page .NET CV" aur "Full CV" buttons already `assets/resources/CV/`
folder se link hain. Bas apni PDFs inhi exact naamon se us folder mein daal dein:

- `Shoaib-Rehman-1Page-NET-CV.pdf`
- `Shoaib-Rehman-Full-CV.pdf`

Agar aap alag naam rakhna chahte hain to `index.html` mein hero-btns wale `href`
values bhi update kar dein.

## 🚀 Netlify Par Deploy Karna (2 Tareeqay)

### Tareeqa 1 — Drag & Drop (Sabse Aasan)
1. https://app.netlify.com par login karein (ya free account banayein).
2. **"Add new site" → "Deploy manually"** par click karein.
3. Is poore `portfolio` folder ko (ya iski ZIP nikaal ke andar ka content) seedha
   drag-and-drop kar dein us page par.
4. 10-20 second mein live link mil jayega (e.g. `random-name.netlify.app`).
5. **Site settings → Change site name** se apna custom subdomain rakh sakte hain
   (e.g. `shoaib-rehman.netlify.app`).

### Tareeqa 2 — Netlify CLI (Agar terminal use karte hain)
```bash
npm install -g netlify-cli
cd portfolio
netlify deploy --prod
```

## ✅ Notes
- Saari external libraries (Bootstrap, Bootstrap Icons, AOS animation, Google Fonts)
  CDN se load ho rahi hain — koi extra setup nahi chahiye, seedha deploy ho jayega.
- Ye pure HTML/CSS/JS site hai (koi build step nahi chahiye), is liye Netlify par
  "Build command" khali chor dein aur "Publish directory" ko `.` (root) rakhein.
- Baad mein jab aap naye projects, certificates ya CV add karain, bas files replace/add
  karke dobara drag-and-drop kar dein ya `netlify deploy --prod` chala dein.
