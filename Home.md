# 🏠 FindMyLivingRoom 
 
![Project Logo](https://github.com/DebashisDhali/FindMyLivingRoom/blob/main/src/assets/images/project_logo.png)

## 1. Team and Title Details  
**Project Title:** *FindMyLivingRoom* – A platform that helps people search for living rooms for both short-term and long-term periods.  

**Team Members:**  

| Serial | Class Roll | Exam Roll | Name               |
|--------|------------|-----------|--------------------|
| 1      | 387        | 210907    | **Debashis Dhali** |
| 2      | 393        | 210913    | **Anup Podder**    |
| 3      | 394        | 210914    | **Md. Rakibul Islam** |
| 4      | 399        | 210919    | **Md. Azmain Fayek**  |

---

## 2. Overview of the Project  
*FindMyLivingRoom* is a web-based platform that connects people searching for living rooms with owners who want to rent them out. The platform is designed for both short-term (days/weeks) and long-term (months/years) rentals.  

- **Target Platform:** Web & Mobile (responsive web application).  
- **Visual Style:** Minimal, modern UI with clean layouts, soft colors, and high readability.  
- **Audio Style:** Light notification sounds for actions such as login success, booking confirmation, and message alerts.  

---

## 3. Project Flow Screens and Flow  

1. **Homepage** → Overview of the platform + Featured Listings.  
2. **Login / Sign Up** → User authentication screen.  
3. **Main Menu** → Navigation to Search, My Bookings, Messages, Profile.  
4. **Search Screen** → Filter and search available living rooms (location, budget, time).  
5. **Room Details Page** → Shows room images, description, price, availability, and booking button.  
6. **Booking Confirmation** → Checkout and confirmation screen.  
7. **Messages/Chat** → Communication between renter and owner.  
8. **Profile Screen** → User details, saved listings, past bookings.  
9. **Closing/Credits Page** → Project information and developer credits.  


# 📊 Flow Diagrams Overview

This section provides descriptions of the three core actor flow diagrams in the *FindMyStay* platform: **Room Seeker**, **Landlord**, and **Admin**. Each diagram includes both the image and workflow description.

---

## Room Seeker Flow Diagram  

![Room Seeker Flow Diagram](https://github.com/DebashisDhali/FindMyLivingRoom/blob/main/src/assets/images/Room_Seeker_Flow_Diagram.png)

The **Room Seeker Flow Diagram** represents the step-by-step activities of a user searching for accommodation in the *FindMyStay* platform. It begins with **account registration and login**, followed by **optional password reset** if needed. Once authenticated, the seeker can **set preferences** such as location, budget, and room type, which are used to **search available rooms**.  

Search results display a **match score**, and if the score meets the threshold, the user can directly **contact the landlord**. Seekers also have options to **save listings** for later, **rate rooms** after a stay, **view ratings** left by others, or **report suspicious listings**. In urgent cases, the **emergency mode** provides instant booking suggestions. The flow ends once the desired action (booking, saving, reporting, or emergency use) is completed.  

This diagram ensures that all **user interactions are structured, verified, and preference-driven**, creating a transparent and efficient room-hunting process.  

---  

## Landlord Flow Diagram  

![Admin Flow Diagram](https://github.com/DebashisDhali/FindMyLivingRoom/blob/main/src/assets/images/Landlord_Work_Flow.png)

The **Landlord Flow Diagram** illustrates the workflow for property owners using the *FindMyStay* platform. It begins with **account registration and login**, followed by **identity verification** to build trust and ensure listing authenticity. Verified landlords can **list new rooms**, and later **edit or delete** those listings to keep information accurate.  

When a room seeker shows interest or achieves a high **match score**, landlords receive **match notifications**, can **view seeker profiles**, and initiate **direct chat** with them through in-app or external communication. After a rental period ends, landlords may also **rate tenants** to help maintain transparency.  

This flow ensures that landlords have full control over their property listings while maintaining secure and trustworthy interactions with seekers.  

---

Admin Flow Diagram

![Admin Flow Diagram](https://github.com/DebashisDhali/FindMyLivingRoom/blob/main/src/assets/images/Admin_Work_Flow.png)

The Admin Flow Diagram outlines the administrative responsibilities within the FindMyStay system. The flow starts with admin registration and login, granting access to platform-wide management tools. Admins are primarily responsible for verifying landlord tasks, such as reviewing user reports of fake or abusive listings and applying necessary actions by verifying identities and room listings, ensuring that only trusted content is visible to users.

They also handle moderation by suspending listings or accounts. Additionally, admins can manage platform settings, including system configurations, match score thresholds, and emergency mode policies.

This flow ensures the platform remains safe, reliable, and transparent, protecting both room seekers and landlords while maintaining overall system stability.

