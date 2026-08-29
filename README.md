# TaskBD
Telegram Mini App reward platform foundation.

Identity model: Telegram numeric User ID = TaskBD User ID. No separate signup/login/profile creation.

Included: Next.js Mini App UI, Telegram initData validation, automatic Firestore user creation, referral link using Telegram ID, wallet foundation, secure default-deny Firebase rules, AdsGram configuration variables, Vercel-ready setup.

Important: Ads completion and bKash/Nagad payouts are not faked. Production reward crediting must follow AdsGram's current supported SDK/event contract and server-side duplicate/limit checks. Payouts should be admin-reviewed until an authorized payment API is connected.
