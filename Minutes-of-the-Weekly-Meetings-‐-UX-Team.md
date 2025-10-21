# Welcome to the Project UX Team Wiki!  

**Purpose:** 
This section documents the UX team’s work, design decisions, and collaboration with product and engineering. It tracks research insights, wireframe updates, usability tests, and design system progress—promoting transparency, alignment, and a user-centered approach throughout the project.
 
---
 
## Table of Contents  
- Team meetings are scheduled on Tuesday at 2 PM PST.
---

<details>
<summary>Meeting - 10/21/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Rao
- Devansh Kohli
- Aditi Shrivastava
- Pranitha P
- Saikiran Poosa
- Vedant Brahmbhatt

### Meeting Minutes:

#### Dashboards
- Mockups of all dashboards needed.
- Status checkbox on dashboards should have the option to select 'all' as well as the others, and there should be an indication on which status filters have been set. The status column is redundant and should only appear if 'all' is selected
- Type in the column should be in-person or remote
- For super admin/admin/stewards, the dashboard should have the title 'All Requests', not 'My Requests'
- Remove pagination and introduce magic scrolling (rows appear as we scroll)

#### Create Help Request Page
- Add voice recording/transcribing functionality for description. Users should be able to listen back to what they recorded and re-record if necessary. Mockup needed (Mic icon or something similar to WhatsApp voice notes)
- Add upload functionality, users should be able to upload up to 5 documents/pictures to support the request. They must also be able to remove them if needed. Mockup needed (Paper clip or something similar to Gmail)

#### Search Feature
- Users should be able to search throughout the Saayam website, for anything they may need (volunteer names, settings, etc.) (similar to Reddit)
- Mockup needed.

#### Group Forums
- Users are able to join common forums so that everyone in the forum is able to see that help request/post.
- Mockup needed.

</details>

<details>
<summary>Meeting - 10/14/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Rao
- Meghana

### Meeting Minutes:

Hi everyone,
Sharing updates on our meeting from this week, as well as Rao's scrum call earlier today. Here are some action items: 
### **Prod Wiki Page – 1.0 MVP Support**

#### **Action Items**
1. **Add Role Columns in Prod Wiki Page**
   * Check with the **Product Manager** and add columns for:
     * **UX Engineer**
     * **UI Engineer**
     * **QA Engineer**
   * All three roles will be marked as **responsible** for their respective sections.

2. **Sign-Off Accountability**
   * For each **page** and **feature**, assign and record the individuals responsible for **final sign-off**.

1. **Volunteer Dashboard**
   * Display **only managed requests** (requests where the user is a **Lead Volunteer** or **Helping Volunteer**).
   * **Remove** the “Become a Volunteer” button.

2. **Page Naming Convention**
   * Ensure **consistent naming** across all pages following **standard conventions**.
3. **Beneficiary Dashboard**
   * Access limited to **general users** of the application.
4. **Application Groups Page**
   * Refer to **Saayam GitHub repository** for the detailed **breakdown of application groups**.
5. **Profile Page – User Preferences**
   * Fix the **UI component** for **First Language Preferences**:
    * “English” option is currently **not getting selected** — needs resolution.
6. **Beneficiary Dashboard – Request Tables**
   * Under **My Requests** and **Others’ Requests**, add a new **“On Behalf Of”** column in the table.
   * Include a **“Request”** column as well for better clarity.

</details>

<details>
<summary>Meeting - 10/07/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Devansh
- Vinay
- Meghana

### Meeting Minutes:

Discussed proress on action items for 1.0 MVP release.
- Meghana handling sign up page and reset passwords page
- Dashboards - talk to Rao about edits and contact product managers

</details>


<details>
<summary>Meeting - 09/30/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Devansh
- Jayshree
- Meghana
- Rao

### Meeting Minutes:

All action items below refer to 1.0 MVP release - 
- Sign up page: Allow users to know what is required and what is not. Since all fields are req, mention on top "All fields required". This informational message will be paired with an error code 1-999.
- Password reset: Same issue as above, here red asterisk (*) acceptable. "Submit" button should be renamed to "Reset", and the back/cancel button should be next to the reset button.
- All error codes need to be logically assigned
- Need to create 1.0 MVP mockups page and populate with mockups/screenshots. Do this for all pages in order of how the user will interact with them.
- Contact Product owners of each page and let them know of these changes/suggestions.

</details>



<details>
<summary>Meeting - 09/23/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Devansh
- Jayshree
- Urmik
- Rao

### Meeting Minutes:

All action items below refer to 1.0 MVP release - 

- Goal is to go through every single page and come up with a list of things that we can improve for 1.0 MVP.
- Prioritize WebApp, but UX elements of WebApp and MobileApp should be the same functionally - update mockups on GitHub.

Priority: Dashboards, Notifications

Some things already noted:
- Sign-up page does not say which fields are required and which are not (red asterisks)
- Notifications page needs to be paginated
- Breadcrumb designs needed everywhere

</details>


<details>
<summary>Meeting - 09/02/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Devansh
- Meghana
- Maithilee
- Rao

### Meeting Minutes:

All action items below refer to 1.0 MVP release

1st Priority: Ad Integration -
- Currently we have some ads on webapp, used Google AdSense.
- Need to add more as a way to earn passive income
  - No inappropriate content
  - Does not interfere with content on website
- Could potentially gameify ads, as that increases retention and therefore income
- Need to also introduce ads on mobile app (AdMob or something similar)



2nd Priority: Mobile and Web Mockups - 
https://github.com/saayam-for-all/ux/wiki/Mobile-and-Web-Mockups
- Should organize the table in above link in order of how the end user will interact with the website/app
- Need to go through every link on website and finalize designs and user experience.
- Home page: Need to maintain consistency between web and mobile app - “Donate”, “Contact-Us”, “Login”, and “Create Account” buttons.
- Login and forgot password page: Need a cancel/go-back button
- Dashboard: We need to finalize beneficiary and volunteer dashboards (all others lower priority) https://github.com/saayam-for-all/docs/wiki/Application-groups,-their-privileges-and-dashboards



3rd Priority: Help Request - 
- Creating help requests, we need UI for document upload. Users should be able to upload up to 5 attachments (docs or pics)
- Users should also be able to record their voice to create help request.



4th Priority: All Other Pages -
- Finalize all other pages
- Next to users’ names on the website, there should be icons for email, text, phone, and video call


5th Priority: Marketplace -
- Idea similar to facebook, a marketplace integrated into Saayam for all
- Users able to post and browse products after logging in

</details>


<details>
<summary>Meeting - 08/26/2025</summary>

### Date & Time: Tuesday (Weekly) - 2 PM PST - Pacific Time (USA)

### Attendees:  

- Devansh Kohli
- Meghana Karri
- Achyut Khanpara

### Items moved to completed:
- All 0.5 MVP-related tasks

### Items in progress:
- ux #1: EPIC: Create mockups for Profile page
- ux #31: Banner Redesign (assigned to Achyut)

### Items in to-do:
- ux #15: Create an Animated Snippets for Saayam MVP Homepage
- ux #29: Explore Layout Options for Ad Integration in Desktop Mockups (0.8 MVP)

</details>

<details>
<summary>Meeting - 04/09/2025</summary>

### Date & Time:Wednesday - 5 PM PST - Pacific Time (USA)

 
### Attendees:  

- Shrushti Gawade
-  Meghana Karri


### Topics Discussed:  
We will begin tracking team-specific tasks on a weekly basis, including both tasks completed in the previous week and those completed in the current week. This will help us monitor progress and better understand the time taken to complete each task.
Discussed allocation of the mobile mockup tasks to new volunteers to ensure balanced workload distribution and onboarding into active design efforts.

- **Challenges/Blockers:** No blockers reported. The team is focused on working on the mobile mockups.
 
</details>

<details>
<summary>Meeting - 03/25/2025</summary>
 
### Date & Time:Tuesday (BiWeekly) - 2 PM PST - Pacific Time (USA)

 
### Attendees:  

- Shrushti Gawade
-  Meghana Karri
- Sourabh
- Akshata
- Sakshi

### Topics Discussed:  
Reviewed the project tracker, updated outstanding issues, and accurately categorized them for improved tracking and resolution. 

- **Challenges/Blockers:** No blockers reported. The team is focused on setting up the initial framework for collaboration.
- **Next Steps:** Proceed with the scheduled meetings to discuss progress, assign tasks, and identify any dependencies or challenges.
 
</details>
 
