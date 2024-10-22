### Start Page Layout (HTML Structure) - Public CMS

---

This is a simple HTML layout designed for a CMS landing page. The page includes several sections that introduce the CMS tool, showcase templates, introduce the development team, and provide contact information, among other features. Below is a breakdown of the main elements and their purpose.

---

### **HTML Structure Overview**

#### **1. Main Header Section**
This section includes the header and a slogan introducing the CMS tool, along with a background image or color. 

```html
<div class="StartPage">
    <div class="StartPage-div0" id="Home">
        <div class="StartPage-div0-text">
            <h1>PUBLIC</h1>
            <h4>Enkelt att skapa, Kraftfullt att publicera</h4>
        </div>
    </div>
</div>
```

- **Title**: The main CMS title "PUBLIC."
- **Slogan**: "Enkelt att skapa, Kraftfullt att publicera" (Simple to create, Powerful to publish).

#### **2. About the Tool (Om Verktyget)**
A section explaining the features of the CMS, showcasing its ease of use, scalability, and suitability for both small businesses and larger organizations.

```html
<div class="StartPage-div1" id="Specs">
    <div class="grid-container">
        <div class="grid-item">
            <h2>Om Verktyget</h2>
            <p>Med vårt kraftfulla och användarvänliga CMS...</p>
        </div>
        <div class="grid-item">
            <img class="imgdator1" src="/Image/LandingPage.png" alt="Data" />
        </div>
    </div>
</div>
```

- **Content**: Brief introduction to the CMS and its key benefits.
- **Image**: An illustrative image of the landing page or dashboard.

#### **3. Templates Section**
This section highlights pre-made templates that users can use to quickly create their website.

```html
<div class="StartPage-div2" id="Templates">
    <h2>Våra Mallar</h2>
    <div class="grid-container">
        <div class="grid-item">
            <img class="imgdator" src="/Image/public-mall.png" alt="Data" />
        </div>
        <div class="grid-item">
            <h4>Börja skapa med våra färdiga mallar</h4>
            <p>Spara tid och resurser genom att publicera innehåll...</p>
        </div>
    </div>
</div>
```

- **Image**: Displays a preview of the template designs.
- **Content**: Describes the advantages of using the provided templates.

#### **4. Team Introduction**
This section introduces the team members behind the development of the CMS, each with their role and a link to their LinkedIn profile.

```html
<div class="StartPage-div3" id="Team">
    <h2>Lär känna teamet bakom Public</h2>
    <div class="StartPage-div-grid2">
        <!-- Team Members -->
        <div class="team-member">
            <div class="team-member-content">
                <img src="/Image/Andreas-Bild.png" alt="Andreas Hohwü-Christensen">
                <p>Andreas Hohwü-Christensen</p>
                <ul>
                    <li>Roll: Fullstackutvecklare & Testare</li>
                    <li><a href="https://www.linkedin.com/in/andreas-hohw%C3%BC-christensen-662311240/" target="_blank">LinkedIn-profil</a></li>
                </ul>
            </div>
        </div>
        <!-- Additional Team Members... -->
    </div>
</div>
```

- **Team Members**: Each team member is displayed with their photo, name, role, and a link to their LinkedIn profile.

#### **5. About ZoCom**
This section introduces the company ZoCom, which is responsible for developing this CMS, and explains why someone should choose their solutions.

```html
<div class="main-section" id="Zocom">
    <div class="StartPage-div4">
        <div class="StartPage-div-grid4">
            <article class="about-us">
                <h2>Vi på ZoCom</h2>
                <p>På ZoCom är vi passionerade för att skapa framtidens lösningar...</p>
            </article>
            <article class="why-choose-us">
                <h2>Varför välja oss?</h2>
                <p>- Innovativa projekt och tekniker</p>
                <p>- En platt organisation med mycket inflytande</p>
                <p>- Stark laganda och gemenskap</p>
                <p>- Flexibilitet och anpassade arbetssätt</p>
            </article>
        </div>
    </div>
</div>
```

- **About ZoCom**: Explains the company's mission and vision.
- **Why Choose Us**: Highlights key reasons to choose ZoCom, including innovative projects, strong teamwork, and flexible work practices.

#### **6. Contact Information**
This section shows the company’s logo and includes a Google Maps iframe for displaying ZoCom's location.

```html
<div class="StartPage-div5" id="Contact">
    <div class="StartPage-div-grid">
        <div class="StartPage-div5-Contact">
            <h1>PUBLIC</h1>
            <h2>En del av</h2>
            <img class="imgdator2" src="/Image/original.png" alt="ZoCom">
        </div>
        <div class="map-container">
            <iframe src="https://www.google.com/maps/embed?pb=..."></iframe>
        </div>
    </div>
</div>
```

- **Company Information**: Displays the CMS's association with ZoCom and includes their logo.
- **Google Maps Embed**: Displays the location of ZoCom on Google Maps.

---

### **Styling and Class Definitions**

Each section uses classes such as `StartPage-div0`, `grid-item`, `team-member`, and others for layout and styling. Below are the key points for the CSS structure:

- **Grid Layout**: Several sections utilize a grid layout (`grid-container`, `grid-item`) for structuring content in rows and columns.
- **Responsive Design**: Sections are designed with class names that likely correspond to responsive behaviors (e.g., flexible images and content for different screen sizes).
- **Consistency**: Common styling classes like `team-member` and `imgdator` ensure consistent formatting for repeated elements such as team member profiles and images.

---

### **Conclusion**

This HTML structure outlines the main landing page for the **Public CMS**. It provides a professional and visually appealing introduction to the CMS tool, its templates, the team behind the development, and the organization ZoCom. Each section serves a distinct purpose, guiding the user through the key features and benefits of using the CMS.