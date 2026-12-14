BOOSTORA AI HUB — RELEASE PACKAGE

ফাইলসমূহ
1) index.html — Customer Telegram Mini App
2) admin.html — Admin Panel
3) setup_extension.sql — নতুন Support, Social Order, AI/VPN Order, Settings টেবিল
4) supabase/functions/quick-handler/index.ts — Telegram initData যাচাইসহ Backend
5) supabase/config.toml — quick-handler-এ Supabase JWT gateway check বন্ধ; কারণ এখানে Telegram signed initData নিজে যাচাই হয়।

গুরুত্বপূর্ণ
- এই প্যাকেজটি আপনার বর্তমান Supabase URL, Publishable Key এবং Admin UID ব্যবহার করে।
- BOT_TOKEN, SUPABASE_SERVICE_ROLE_KEY, TELEGRAM_WEBHOOK_SECRET শুধু Supabase Edge Function Secrets-এ থাকবে। HTML/JS-এ নয়।
- আগে বর্তমান GitHub index.html, admin.html এবং Supabase quick-handler function-এর backup রাখবেন।
- SQL Editor-এ setup_extension.sql একবার চালাতে হবে। এটি আগের টেবিল/অর্ডার মুছে না; নতুন টেবিল ও policy যোগ করে।
- GitHub Pages repo-তে index.html ও admin.html replace করে commit/push করতে হবে।
- Edge Function quick-handler deploy করতে হবে এবং আগের তিনটি secret একই নামে সেট থাকতে হবে:
  BOT_TOKEN
  SUPABASE_SERVICE_ROLE_KEY
  TELEGRAM_WEBHOOK_SECRET
- Telegram Mini App-এর initData validation এই function-এ হয়। verify_jwt=false কেবল function gateway-এর জন্য; customer authentication function-এর ভিতরে Telegram HMAC signature দিয়ে হয়।
- Admin login আগের Supabase Auth admin UID-তেই সীমাবদ্ধ।

নতুন Customer অংশ
- Social Media platform logo grid → platform services → target link + quantity + live charge → secure order submission.
- AI Tools ও VPN আলাদা page; plan order creates separate plan order.
- Order History product, social এবং plan orders একসঙ্গে দেখায়.
- Help Video link Admin Panel থেকে editable.
- Support ticket ও message conversation; customer identity Telegram initData দিয়ে server-side verify হয়.

সীমাবদ্ধতা / launch check
- Social Media অর্ডার Pending হিসেবে জমা হয়; কোনো third-party provider API স্বয়ংক্রিয়ভাবে চালু করা হয়নি। Admin Panel থেকে order status আপডেট করতে হবে।
- AI/VPN plan order Pending হিসেবে জমা হয়; Admin Panel থেকে status পরিচালনা করতে হবে।
- Help Video URL Telegram channel post link দিতে হবে। Private channel হলে কাস্টমারদের channel access থাকতে হবে।
- এই runtime-এ Supabase/GitHub-এ deploy করা হয়নি এবং live account দিয়ে end-to-end test করা সম্ভব হয়নি। Deploy করার পর Telegram-এর ভিতরে test order, order history, support reply, admin status update পরীক্ষা করে তারপর public launch করবেন।
- কোনো provider API key বা service_role key কখনো customer HTML-এ রাখবেন না।
