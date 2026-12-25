Εργασία για μια Full-Stack εφαρμογή ηλεκτρονικού εμπορίου

Σχεδιασμένη με βάση την αρχιτεκτονική μικρο-υπηρεσιών (RESTful Architecture). Το σύστημα παρέχει μια ασφαλή και κλιμακώσιμη πλατφόρμα για διαχείριση χρηστών, κατάλογο προϊόντων, καλάθι αγορών και επεξεργασία παραγγελιών

Αρχιτεκτονική: 

1)Presentation Layer (Frontend): Angular (SPA) για δυναμική εμπειρία χρήστη.

2)API Layer (Controllers): REST Controllers που διαχειρίζονται τα HTTP requests.

3)Business Logic (Services): Υλοποίηση των επιχειρηματικών κανόνων.

4)Data Access (Repositories): Επικοινωνία με τη βάση δεδομένων μέσω Spring Data JPA

Tech Stack:

Backend (Server Side)

Core Framework: Java 17, Spring Boot 3
Security: Spring Security & JWT (JSON Web Tokens).
Database: MySQL.
Build Tool: Gradle (μέσω Gradle Wrapper).
Key Libraries: Lombok, Jackson, Hibernate.

Frontend (Client Side)

Framework: Angular 16+
Language: TypeScript
State Management: RxJS
Styling: Bootstrap 5 & Custom CSS

Development Setup:

1) Backend (Spring Boot)
Με την χρήση Git Bash μέσα στον φάκελο : 
./gradlew bootRun
Ο Server θα ξεκινήσει στη θύρα: http://localhost:8080

2)Frontend (Angular)
Χρησιμοποιώντας PowerShell μέσα στον φάκελο frontend:
Eγκατάσταση εξαρτήσεων 
npm install
Εύρεση φακέλου 
cd "C:\Users\Hlias\IdeaProjects\brodios-store\frontend"
Εκτέλεση εφαρμογής
ng serve
Η εφαρμογή είναι προσβάσιμη στη θύρα: http://localhost:4200

Build & Deployment (Παραγωγή) :

Backend Build (Δημιουργία JAR)
Για να δημιουργήσετε το αυτόνομο εκτελέσιμο αρχείο .jar:
1)Ανοίξτε Git Bash στον φάκελο backend.
2)Εκτελέστε την εντολή build : ./gradlew clean build
3)Το τελικό αρχείο θα δημιουργηθεί στη διαδρομή: backend/build/libs/store-0.0.1-SNAPSHOT.jar
4)Για να τρέξετε αυτό το αρχείο σε οποιονδήποτε server (Deploy):
java -jar build/libs/store-0.0.1-SNAPSHOT.jar

Frontend Build (Production Optimization)
1)Ανοίξτε PowerShell στον φάκελο frontend.
2)Εκτελέστε την εντολή build για παραγωγή: ng build --configuration production
3)Τα αρχεία θα δημιουργηθούν στον φάκελο: frontend/dist/
4)Αυτός ο φάκελος μπορεί να γίνει deploy σε οποιονδήποτε Web Server 

Βασικές Λειτουργίες:

Authentication: Εγγραφή/Σύνδεση με JWT Tokens.
Product Catalog: Προβολή προϊόντων.
Shopping Cart: Πλήρης διαχείριση καλαθιού (Stateful client side).
Orders: Δημιουργία παραγγελίας και διαχείριση αποθέματος.

API Documentation:
Auth	POST	/api/auth/login	Login & Token Generation
Auth	POST	/api/auth/register	User Registration
Products	GET	/api/products	Get All Products
Orders	POST	/api/orders/create	Submit Order

Author
Developed by Ηλίας Σπηλιώτης

Email: heliasspiliotis@gmail.com
GitHub: https://github.com/heliasspiliotis
Link:https://github.com/heliasspiliotis/brodios_store
