Scheduled for development for minor releases:

## 0.1.0

### 1. Vendor Offerings Views

Two application views that allow a user to browse offerings from vendors that could make good surprises for a user's friends. The first view is a browse view: a feed of items that are highly likely to be purchased for gifting. The second view is an overlay panel that shows details for a selected offering, with CTA and added sales pressure. A user can select a friend from a search component within this view to either A. add the offering to a checkout cart for the selected recipient by selecting "Add to cart", or B. a user can select "Send it" which will immediately purchase the item and notify the recipient.

### 2. Gift Checkout User Experience

A user can select several gifts to be sent to several friends. Once those gifts are selected, assuming the user has selected "Add to cart", the gifts can be purchased in bulk and notifications are sent to recipients. For demonstration purposes, payment methods and credit card transactions are spoofed. However, a user can add a form of payment (fake credit card) inside of this view to perform a fake transaction.

### 3. Real Time Chat

Real time chat will be accomplished initially using a fetch heartbeat in React/Redux, but will later be upgraded to use websockets/Redis. Chat is an important core component to the user experience of the app and easily accessible/highly visible.

### 4. Surprise Hunt Workflow

When a user receives a surprise they must go on a hunt to pick up the surprise. The app gives the user a pin on a map to locate the gift and optional instructions about whom to inquire about the gift, specific details about gift location, etc. Once at the location the recipient selects "I'm here" and a QR code is rendered. The vendor must scan this QR code in order for both parties to know what the gifted item is. Once the item has been received the recipient selects "I got my gift", which completes the surprise hunt process.

### 5. (Bonus) User Preferences On Signup

To sign up for the app a user needs only to provide their first and last name, email address and password. However, the app must make as many people connections as possible on signup in order to incentivize gift purchases. To accomplish this, the user is walked through a series of views to add friends from their social friends lists (i.e. Facebook, Twitter, etc., derived from OAuth login, which will be implemented in a later version). All of these views can be skipped by the user if they choose. For demonstration purposes, an arbitrary list of seeded user accounts is presented during signup.