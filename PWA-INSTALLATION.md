# 📱 PWA ინსტალაციის ინსტრუქცია

## კვირის გაკვეთილების ცხრილი - Progressive Web App

ეს არის PWA (Progressive Web App) ვერსია, რომელიც დაინსტალირდება შენს ტელეფონზე როგორც ნამდვილი აპლიკაცია!

---

## 🚀 როგორ დავაინსტალირო?

### Android ტელეფონზე (Chrome):

**მეთოდი 1 - ლოკალური ფაილებიდან:**

1. **ჩამოტვირთე ყველა ფაილი** ერთ ფოლდერში:
   - `schedule-app.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`

2. **გადაიტანე ფაილები ტელეფონზე:**
   - შექმენი ფოლდერი: `/Internal Storage/ScheduleApp/`
   - დააკოპირე ყველა ფაილი ამ ფოლდერში

3. **გახსენი Chrome-ში:**
   - Chrome → ჩანართები → ჩანართის მენიუ (3 წერტილი)
   - Downloads → Internal Storage → ScheduleApp → schedule-app.html

4. **დააინსტალირე:**
   - გამოჩნდება შეტყობინება: "📱 დააინსტალირე აპლიკაცია"
   - დააჭირე "დაინსტალირება"
   - ან Chrome მენიუ (⋮) → "Add to Home screen"

**მეთოდი 2 - ვებ ჰოსტინგიდან (რეკომენდებული):**

1. **ატვირთე ფაილები უფასო ჰოსტინგზე:**
   - GitHub Pages (უფასო)
   - Netlify (უფასო)
   - Vercel (უფასო)

2. **GitHub Pages მაგალითი:**
   ```bash
   # კომპიუტერზე:
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/sandropapavadze/schedule-app.git
   git push -u origin main
   
   # GitHub → Settings → Pages → Source: main branch
   # შენი აპი ხელმისაწვდომი იქნება: https://sandropapavadze.github.io/schedule-app/schedule-app.html
   ```

3. **გახსენი ლინკი ტელეფონის Chrome-ში**

4. **დააინსტალირე:**
   - Chrome მენიუ (⋮) → "Add to Home screen"
   - ან ავტომატური prompt: "დააინსტალირე აპლიკაცია"

---

### iPhone-ზე (Safari):

1. გახსენი `schedule-app.html` Safari-ში
2. დააჭირე Share ღილაკს (📤)
3. აირჩიე "Add to Home Screen"
4. დააჭირე "Add"

---

## ✨ რა მიიღებ?

✅ **აპლიკაცია Home Screen-ზე** - როგორც ნამდვილი Android აპი  
✅ **Offline მუშაობა** - ინტერნეტის გარეშეც იმუშავებს  
✅ **სწრაფი ჩატვირთვა** - Service Worker აჩქარებს აპლიკაციას  
✅ **ავტომატური განახლება** - როცა ფაილები განახლდება  
✅ **Full-screen რეჟიმი** - როგორც ნამდვილი აპი  
✅ **Push შეტყობინებები** (მომავალში დამატებული)  

---

## 🛠️ ტექნიკური დეტალები

### ფაილების სტრუქტურა:
```
ScheduleApp/
├── schedule-app.html      # მთავარი აპლიკაცია
├── manifest.json          # PWA კონფიგურაცია
├── service-worker.js      # Offline ფუნქციონალი
├── icon-192.png          # აპის აიქონი (192x192)
└── icon-512.png          # აპის აიქონი (512x512)
```

### ფუნქციები:
- 📅 კვირის 7 დღის ცხრილი
- ➕ გაკვეთილების დამატება/რედაქტირება/წაშლა
- ⏰ საათები და ხანგრძლივობა
- 📋 კოპირება დღიდან დღეზე
- 💾 localStorage - ავტომატური შენახვა
- 🔄 Service Worker - offline მუშაობა
- 📱 Responsive დიზაინი

---

## ❓ შეკითხვები

**კ: აპი არ ინსტალირდება**  
პ: დარწმუნდი რომ ყველა ფაილი ერთ ფოლდერშია და Chrome-ით ხსნი.

**კ: "Add to Home screen" არ ჩანს**  
პ: Chrome-მა შეიძლება ვერ ამოიცნოს PWA. სცადე ვებ ჰოსტინგიდან (GitHub Pages).

**კ: მონაცემები წაიშალა**  
პ: localStorage-ში ინახება. თუ ბრაუზერის cache გაასუფთავე, მონაცემებიც წაიშლება. მომავალში დავამატებთ cloud backup-ს.

**კ: როგორ განვაახლო აპი?**  
პ: Service Worker ავტომატურად განაახლებს. ან გაასუფთავე cache და თავიდან დააინსტალირე.

---

## 🎉 მზადაა!

ახლა შენ გაქვს სრულფასოვანი Android აპლიკაცია გაკვეთილების ცხრილისთვის! 

იყენებდე ჯანმრთელად! 📚✨
