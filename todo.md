# Ilios Companion App — Development TODO

## Phase 1: Project Setup & Database

- [x] Set up database schema (users, reservations, orders, menu_items, events, event_rsvps, loyalty_transactions)
- [x] Create backend API routes (tRPC routers for auth, menu, reservations, orders, events, loyalty, admin)
- [ ] Seed initial data (menu items, events, admin user)
- [ ] Set up mocked payment gateway (Razorpay mock)
- [ ] Set up mocked OTP service
- [ ] Set up mocked WhatsApp/SMS confirmations

## Phase 2: Onboarding & Authentication

- [x] Build Splash Screen with Ilios branding
- [x] Build 3-screen Onboarding flow (Order, Reserve, Events/Loyalty)
- [x] Build Phone Login Screen with phone number input
- [x] Build OTP Verification Screen (4-digit input, resend, timer)
- [x] Implement mocked OTP logic (any 4-digit code works)
- [ ] Implement session management (JWT tokens, AsyncStorage persistence)
- [ ] Build Settings screen with logout button

## Phase 3: Navigation & Core Shell

- [x] Build Tab Bar navigation (Home, Menu, Events, Profile)
- [x] Implement Tab Bar icons and styling
- [x] Build ScreenContainer wrapper for all screens
- [x] Apply brand colors and typography to theme.config.js
- [x] Generate custom app logo and update app.config.ts

## Phase 4: Home Screen

- [x] Build Home Screen with hero banner
- [x] Add Quick Action buttons (Reserve, Order, Events)
- [x] Display loyalty tier badge + points balance
- [x] Build upcoming events carousel
- [x] Implement empty state ("Your rooftop evening awaits")
- [ ] Add skeleton loaders for events carousel

## Phase 5: Menu & Ordering

- [x] Build Menu Browsing Screen with category tabs (All, Veg, Non-Veg)
- [x] Implement search functionality
- [x] Build Menu Item cards with images, prices, veg tags
- [ ] Build Menu Item Detail sheet
- [ ] Build Cart Screen with quantity controls
- [ ] Build Checkout Screen (delivery type selector, payment summary)
- [ ] Implement mocked Razorpay payment flow
- [ ] Build Order Confirmation Screen with order ID
- [ ] Build Order Status tracker (Received → Preparing → Ready)
- [x] Implement order history in Profile
- [ ] Add skeleton loaders for menu loading

## Phase 6: Reservations

- [ ] Build Reservation flow (date/time picker, party size, table preference)
- [ ] Implement live table availability logic
- [ ] Display refundable deposit amount
- [ ] Build mocked deposit payment flow
- [ ] Build Reservation Confirmation Screen
- [ ] Implement mocked WhatsApp confirmation
- [ ] Build Reservation History in Profile
- [ ] Add "Rebook" functionality for past reservations

## Phase 7: Events & RSVP

- [x] Build Events Listing Screen with hero images
- [ ] Build Event Detail sheet
- [x] Implement RSVP options (Standing / Reserved Table)
- [ ] Build mocked cover charge payment flow
- [ ] Implement Google Calendar integration ("Add to Calendar")
- [ ] Build Event RSVP Confirmation Screen
- [ ] Implement push notification opt-in during RSVP
- [ ] Add event reminders (2 hours before)

## Phase 8: Loyalty & Rewards

- [x] Build Profile Screen with tier badge + points balance
- [x] Build Loyalty Details Screen (points breakdown, tier benefits)
- [ ] Implement points auto-credit on order/reservation completion
- [x] Build Redemption flow (browse perks, redeem, confirmation)
- [x] Display available perks (Free Mocktail, Priority Event Entry, etc.)
- [x] Build Loyalty transaction history
- [ ] Implement tier progression logic (Bronze → Silver → Gold)

## Phase 9: Admin Dashboard

- [x] Build Admin Login (phone + OTP with admin flag)
- [x] Build Admin Home Dashboard (quick stats, quick actions)
- [x] Build Reservations Queue (today's reservations, table assignment, check-in toggle)
- [x] Build Live Order Queue (kitchen display style, status update buttons)
- [x] Build Events Manager (create/edit events, set cover charge/capacity, RSVP list)
- [ ] Build Menu Manager (add/edit/hide items, update prices)
- [ ] Build Loyalty Config screen (points-per-rupee ratio, tier thresholds)
- [ ] Build Push Notification Composer (send to all/filtered by tier)
- [ ] Build Analytics Dashboard (revenue chart, footfall trends, best sellers, no-show %)

## Phase 10: Polish & Error Handling

- [ ] Implement error handling (payment failure retry, table unavailable fallback)
- [ ] Add network error banner with retry button
- [ ] Implement graceful degradation for denied push permissions
- [ ] Add empty states for all screens (no reservations, no orders, no events)
- [ ] Implement skeleton loaders for menu, events, orders
- [ ] Add haptic feedback for button presses
- [ ] Implement smooth animations (page transitions, button feedback)
- [ ] Add loading indicators for async operations
- [ ] Test all user flows end-to-end
- [ ] Verify color contrast and accessibility
- [ ] Test on iOS, Android, and Web

## Phase 11: QA & Delivery

- [ ] Seed realistic data (menu items, events, users, orders)
- [ ] Test all core flows (reservation, ordering, events, loyalty, admin)
- [ ] Verify push notifications (in-app toasts)
- [ ] Test payment mocking (success/failure flows)
- [ ] Verify OTP mocking (any 4-digit code works)
- [ ] Check responsive design on mobile devices
- [ ] Verify app icon and branding
- [ ] Create checkpoint and deliver live app link

## Known Constraints (v1)

- No multi-location support (single venue only)
- No home delivery (pickup and dine-in only)
- No social feed or in-app Instagram clone
- No split-bill or group payment
- No third-party review aggregation
- Push notifications: in-app toasts only (real push on device build)
- Mocked payments, OTP, WhatsApp confirmations
- Admin dashboard integrated in same app (admin login)

## Notes

- All timestamps in IST (UTC+5:30)
- All prices in INR (₹)
- Deposit amount: ₹500 per person (refundable, forfeited on no-show)
- Points ratio: ₹100 spent = 10 points
- Loyalty tiers: Bronze (0-500 pts), Silver (501-1500 pts), Gold (1501+ pts)
- Admin features accessible via same login with admin flag
