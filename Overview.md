# 1. Team and Title Details

**Project Title:** ShebaBondhu – Household Service Booking Platform  

| SL No. | Team Members             | ID         | Role              | Contribution Focus         |
|--------|------------------------|-------------|------------------|---------------------------|
| 1      | Umme Nafisa Anjum Kotha (K)  | 2154901047  | UI Design         | Overall coordination, UI flow |
| 2      | Jawad Anjum Fahim (JA)  | 2254901022  | Backend Developer | Booking & payment logic    |
| 3      | Ruponti Muin Nova (RM)  | 2254901038  | Frontend Developer| Homepage & service search  |
| 4      | Sadia Alam (SA)         | 2254901048  | QA / Documentation| Testing and wiki contributions |
| 5      | Muttakin Mahmud (MM)    | 2254901120  | Assets & Integration| Icons, images, linking assets |

# 2. Overview of the project
ShebaBondhu is a digital platform designed to make everyday household services in Bangladesh easily accessible, safe, and reliable. Users can quickly find, book, and track verified service providers such as electricians, plumbers, and cleaners, while local workers gain opportunities to connect with new customers and grow their income.
 
At present, finding household service providers in Bangladesh often depends on word of mouth or unverified advertisements, which creates uncertainty and safety concerns. ShebaBondhu solves this by:  
- Offering a one-stop mobile solution for booking trusted professionals.  
- Providing verified service provider profiles with user ratings and reviews.  
- Enabling real-time tracking of service providers.  
- Including an SOS feature for emergencies.  
- Creating new opportunities for skilled local workers to reach more customers and build a fair reputation.  
- Supporting package bookings for long-term arrangements such as regular maintenance.  

Target Platform  
- **Primary:** Mobile application (Android & iOS)  
- **Secondary:** Web application  

Visual Style  

- Clean, modern, and intuitive UI/UX  
- Bright, friendly color palette with emphasis on trust and reliability (e.g., blue, green, white)  
- Minimalist icons and illustrations representing household services  
- Smooth navigation focused on ease of use for all age groups  

# 3. Project Flow Diagram Documentation

- **Project Flow Diagram:**

```mermaid
graph TD
    subgraph Authentication_and_Profile_Creation_Flow
        A[Start] --> B[Landing Page]
        B -- "New User?" --> C[Registration Page]
        C -- "Register as Homeowner" --> D_HO{Provide Valid Details<br/>Email/Phone/Google}
        C -- "Register as Service Provider" --> D_SP{Provide Valid Details<br/>Name, Phone, Email, Service Types,<br/>Address, Experience, Certifications, ID}
        D_HO -->|Valid| E_HO[Homeowner Account Created]
        D_SP -->|Valid| E_SP[Service Provider Account Created]
        D_HO -->|Invalid/Duplicate| C
        D_SP -->|Invalid/Duplicate| C
        E_HO --> F_HO[Prompt to Complete Profile<br/>Name, Address, Phone if missing]
        E_SP --> F_SP[Prompt to Complete Profile<br/>Service details if incomplete]
        E_HO --> G[Login Page]
        E_SP --> G[Login Page]
        G --> I[Enter Credentials]
        I -- "Use Email/Phone" --> J[Email OTP Verification]
        J -- "Correct OTP" --> L_ROLE{Check User Role}
        J -- "Wrong OTP" --> K[Error Message - Wrong OTP]
        K --> J
        I -- "Use Google" --> L_ROLE
        I -- "Invalid Credentials" --> M[Error Message - Invalid Credentials]
        M --> G
        I -- "Forgot Password?" --> P[Forgot Password Page]
        I -- "User selects Remember Me" --> O[Stay Logged In] --> L_ROLE
        L_ROLE -->|Homeowner| L_HO[Homepage Homeowner]
        L_ROLE -->|Service Provider| L_SP[Homepage Service Provider]
        
        %% Profile Completion Check
        L_HO --> PC_HO{Profile Complete?}
        L_SP --> PC_SP{Profile Complete?}
        PC_HO -->|No| F_HO
        PC_SP -->|No| F_SP
        PC_HO -->|Yes| HO_MAIN[Homeowner Main Features]
        PC_SP -->|Yes| SP_MAIN[Service Provider Main Features]
    end

    subgraph Password_Reset_Flow
        P --> Q[Enter Email/Phone Number]
        Q --> R[Send Verification Link / OTP]
        R --> S[Verify OTP Successfully]
        S --> T[Create New Password]
        T --> G
    end

    subgraph Homeowner_Primary_Service_Flow
        HO_MAIN --> V[Search for Service]
        V -- "Enter Service Type & Location" --> W[Search Results Page]
        W -- "No Active Providers Found" --> X[Display No Providers Message<br/>Try Another Search]
        W --> Y[List of Active/Available Providers<br/>Name, Rating, Availability]
        Y --> Z[View Provider Profile]
        Z --> A1{Choose Service Type}
        A1 -- "One-time Service" --> B1[Book Single Service]
        A1 -- "Service Package" --> B1_PKG[Book Service Package<br/>Select Start Date & Duration]
        B1 --> C1[Booking Confirmed]
        B1_PKG --> C1_PKG[Package Booking Confirmed<br/>Recurring Appointments Scheduled]
        C1 --> D1[Active Service Page]
        C1_PKG --> D1
        D1 -- "Open Chat" --> E1[Real-time Chat with Provider<br/>Send Messages & Media]
        D1 -- "Track Provider" --> F1[Live Location Tracking<br/>Real-time GPS Updates]
        D1 -- "Emergency SOS" --> G1[SOS Alert Sent to Provider<br/>& Emergency Contacts]
        G1 --> H1[SOS Confirmation<br/>Response Time Estimate]
        D1 -- "Service Provider Arrives" --> D1_ACTIVE[Service In Progress]
        D1_ACTIVE --> I1[Service Completed]
        I1 --> J1[Service History]
        J1 --> K1[View Completed Service Details<br/>Payment Receipt & Provider Info]
        K1 --> L1[Rate & Review Provider<br/>1-5 Stars & Written Review]
        K1 -- "Book Again" --> B1
        
        %% Service History Navigation
        HO_MAIN --> J1_DIRECT[View Service History]
        J1_DIRECT --> J1_LIST[List All Past Services<br/>Most Recent First]
        J1_LIST --> K1
    end

    subgraph Service_Provider_Primary_Service_Flow
        SP_MAIN --> M1[Manage Services & Packages]
        M1 -- "Create Service Package" --> N1[Define Package Details<br/>Name, Services, Frequency, Duration, Price]
        N1 --> N1_VIS[Package Visible on Public Profile]
        M1 -- "Receive Booking Request" --> O1{Accept Booking?}
        O1 -->|Accept| O1_CONF[Booking Confirmed - SP Side]
        O1 -->|Decline| O1_DECL[Booking Declined]
        O1_CONF --> P1[Active Service Management]
        P1 -- "Open Chat" --> Q1[Real-time Chat with Homeowner<br/>Share Updates & Ask Questions]
        P1 -- "Start Journey to Location" --> R1[Share Live Location<br/>GPS Tracking Active]
        P1 -- "Receive SOS Alert" --> S1[Emergency SOS Received<br/>Respond Immediately]
        S1 --> S1_RESP[Provide Emergency Response]
        P1 -- "Arrive & Complete Service" --> T1[Mark Service as Completed]
        T1 --> U1[Service History - Provider View]
        U1 --> V1[View Job Details<br/>Service Type, Homeowner, Earnings]
        V1 --> W1[View Received Ratings & Reviews<br/>Customer Feedback]
        
        %% Direct Service History Access
        SP_MAIN --> U1_DIRECT[View Service History]
        U1_DIRECT --> U1_LIST[List All Completed Jobs<br/>Most Recent First]
        U1_LIST --> V1
        
        %% Package Management
        N1_VIS --> PKG_BOOK[Package Booked by Homeowner]
        PKG_BOOK --> PKG_SCHED[Recurring Service Schedule Created]
        PKG_SCHED --> PKG_REMIND[Service Reminder Notifications]
        PKG_REMIND --> P1
    end

    subgraph Profile_Management_Flow
        PROF_START[Access Profile] --> X1[View Current Profile]
        X1 --> Y1[Upload/Update Profile Picture]
        Y1 --> Y1_SAVE[Profile Picture Updated]
        X1 -- "Edit Profile" --> Z1[Edit Profile Details Form]
        Z1 -- "Save Valid Changes" --> A2[Changes Saved & Reflected Immediately]
        Z1 -- "Invalid/Missing Mandatory Fields" --> B2[Error Message - Fix Required Fields]
        B2 --> Z1
        X1 -- "Delete Account" --> C2[Delete Account Confirmation]
        C2 -- "Confirm Deletion" --> D2[Account Deactivated/Removed]
        C2 -- "Cancel Deletion" --> E2[Account Remains Active]
        E2 --> X1
        
        %% Profile Completion Flow
        F_HO --> PROF_COMP_HO[Complete Homeowner Profile<br/>Name, Address, Phone]
        F_SP --> PROF_COMP_SP[Complete Service Provider Profile<br/>Service Types, Areas, Certifications]
        PROF_COMP_HO -- "All Mandatory Fields Filled" --> HO_MAIN
        PROF_COMP_SP -- "All Mandatory Fields Filled" --> SP_MAIN
        PROF_COMP_HO -- "Missing Required Fields" --> PROF_ERR[Error: Complete Required Fields]
        PROF_COMP_SP -- "Missing Required Fields" --> PROF_ERR
        PROF_ERR --> F_HO
        PROF_ERR --> F_SP
    end

    subgraph Notifications_Flow
        NOTIF_TRIGGER[Notification Event Occurs<br/>Booking, Cancellation, Updates, Messages] --> G2{Notifications Enabled?}
        G2 -->|Enabled| H2[Show Pop-up Notification<br/>Sound/Badge Alert]
        G2 -->|Disabled| I2[No Pop-up Alert<br/>Store in History Only]
        H2 --> J2[Open Notifications Panel]
        I2 --> J2
        J2 --> J2_LIST[Display All Notifications<br/>Recent First]
        J2_LIST --> K2[Mark Notifications as Read<br/>When Viewed]
        
        %% Notification Types
        NOTIF_TRIGGER --> NOTIF_BOOK[Booking Confirmed/Cancelled]
        NOTIF_TRIGGER --> NOTIF_MSG[New Chat Message Received]
        NOTIF_TRIGGER --> NOTIF_SOS[SOS Alert Received]
        NOTIF_TRIGGER --> NOTIF_RATING[New Rating/Review Received]
        NOTIF_TRIGGER --> NOTIF_REMIND[Service Reminder<br/>Package Schedule]
    end

    subgraph Real_Time_Chat_Flow
        CHAT_START[Open Chat from Active Service] --> CHAT_WIN[Chat Window Opens]
        CHAT_WIN --> CHAT_HIST[Display Previous Messages<br/>If Any Exist]
        CHAT_HIST --> CHAT_INPUT[Type & Send Message]
        CHAT_INPUT --> CHAT_SEND[Message Sent]
        CHAT_SEND --> CHAT_RECV{Recipient Online?}
        CHAT_RECV -->|Online| CHAT_INSTANT[Message Delivered Instantly<br/>Sound/Badge Notification]
        CHAT_RECV -->|Offline| CHAT_STORE[Message Stored<br/>Notification on Next Login]
        CHAT_INSTANT --> CHAT_REPLY[Recipient Can Reply]
        CHAT_STORE --> CHAT_OFFLINE_NOTIF[Offline Notification Sent]
        CHAT_REPLY --> CHAT_HIST
        CHAT_WIN -- "Close Chat" --> CHAT_CLOSE[Chat History Preserved<br/>Under Booking Record]
        
        %% Media Support
        CHAT_INPUT --> CHAT_MEDIA[Send Photos/Documents]
        CHAT_MEDIA --> CHAT_SEND
    end
```

# 4. User Interface

- Homeowner Dashboard: Booking services, SOS button, service history
- Service Provider Dashboard: Notifications of new requests, SOS alerts highlighted
- Homeowner Dashboard(Searching):Search services,location,category.
- Service Provider Dashboard(Searching):Services according to skills,ratings,locations,discover,booking.

Diagrams 
- **Homeowner and Service Provider Searching**
  ![Home Service Searching UI](https://raw.githubusercontent.com/rupontinova/ShebaBondhu/e295f7708c3a44702a5d848ab7b53e0f1448e462/images/UI/HomeServiceSearchingUI.jpg)
- **Rating and Review**
![Rating and Review UI](https://github.com/rupontinova/ShebaBondhu/raw/e295f7708c3a44702a5d848ab7b53e0f1448e462/images/UI/RatingReviewUI.jpg)
- **Service Story**
![Service Story UI](https://raw.githubusercontent.com/rupontinova/ShebaBondhu/main/images/UI/ServiceStoryUI.jpg)

- **Homeowner Flow on Emergency Request:**

![Homeowner Sos](https://github.com/rupontinova/ShebaBondhu/blob/c00513fa76906f2e76fa5ea0fe7ebaa26d58a13d/images/UI/HomeownerSos.jpg?raw=true)
- **Service Provider Flow on Emergency Request:**
 ![Service Provider SOS](https://raw.githubusercontent.com/rupontinova/ShebaBondhu/c00513fa76906f2e76fa5ea0fe7ebaa26d58a13d/images/UI/ServiceProviderSos.jpg)
- **Homeowner Flow on PackageBooking:**

![HomeOwner Package Booking](https://github.com/rupontinova/ShebaBondhu/raw/c00513fa76906f2e76fa5ea0fe7ebaa26d58a13d/images/UI/HomeOwnerPackageBooking.jpg)

- **Homeowner Flow on Live Tracking:**

![Live Track UI](https://github.com/rupontinova/ShebaBondhu/raw/main/images/UI/livetrack.jpg)

- **Authentication Flow:**
  ![Authentication Flow](https://github.com/rupontinova/ShebaBondhu/blob/1e2216ca795219dde8983dd49541fb900c4c89cc/images/UI/Auth_By_RM_UI.jpg?raw=true)
- **User Chatbox**
![chatbox_UI_sadia](https://github.com/rupontinova/ShebaBondhu/blob/1e2216ca795219dde8983dd49541fb900c4c89cc/images/UI/chatbox_UI_sadia.jpeg?raw=true)


# 5. Usage
- Homeowner login → dashboard → request services
- Service Provider login → dashboard → accept jobs
- SOS button → triggers urgent notifications
# 6. Assets
- Images: Homeowner flow diagram on SOS, service provider flow diagram on SOS
- Sounds: Notification alert, SOS alert tone



