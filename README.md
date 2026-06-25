# booktwin

Final project for the building AI course

## summary
An AI-powered mobil application that connects people around the world who are reading or have read the exact same books.It helps user find their "reading twins," shareinsights, and discuss their favorite litareture globally.
## Background
Many avid readersoften feel isolated because they cannot find anyone in their immediate social circle who reads the same books, especially when it comes to specific genres or niche titles.

This project addresses several key issues:
* **Intellectual Isolation:** Reades lack a platform to deeply discuss specific book chapters or ideas with someone on the exact same reading journey.
*  **Language Barriers:** Finding global discussion partners can be hard without a structured platform.
*  **Lack of Community:** Traditionals book clubs are often limited by geography and general themes rather then specific, shared reading timelines.
  
My motivations comes from the desire to leverageAI to bridge cultural gaps and create meaningful, global connections through the shared love of literature.
## Data Source and AI Methods
The application will rely on book metadata and user-generated data to create accurate connections.

* **Data Sources:** * Open source book databases ( such as Open Library API or Google Books API) for book details, genres, and aouthors.
  *User profiles including current reading lists, reading pace, Language preferences, and past reviews
* ** AI Methods:**
  * **Recomemmendation Systems (Collaborative & Content-Based Filtering):** To suggest new books based on whaNaturt your "reading 
 twins" are enjoying.
  * **Natural Language Processing (NLP):** To analyze user reviews and discussion topics, ensuring people with similar insights or reading styles are matched.
  *  **Clustering Algorithms (e.g., K-Means):** To group users dynamically based on their reading speed, favorite genres, and geographical/Language preferences.
## How it Works
The application provides a seamless experice for readers to connect globally these steps:

1. **Profile Creation:** Users sign up and select their current reading list, preferred languages speed (e.g., 20 pages a day).
2. **Book Tracking:** When a user starts a new book, they log it into the app.
3. **AI Matching:** The AI algorithm istantly scans the global database to find other users who are currently on the exact same chapter or book.
4. **Connection & Discussion:** Users are automatically placed into private "Reading Twin" chats or small, dynamic group hubs where they can safetly discuss the book without spoiling it for others.
5. **Smart Suggestions:** As users finish books,  the AI recommends their next read based on what their most compatible reading twins voted highly.
## Limitations and Next Steps
While the concept is exciting, there are some challenges to address:
* **Spoiler Control:** Ensuring users do not accidently spoi future chapters for their reading twins. A strict chapter-by-chapter locking system will be needed.
* **Language Disparitions:** If a niche book is read by someone in Turkey and someone in Japan, they might need AI-powered real-time translation features to comminicate effectively.
* **Cold Start Problem:** New users might not find a perfect match immediately until the application gains a larger global user base.

**Next Steps:** Developing a simple prototype using a web framework (Like Streamlit or Flask) and testing the macthing algorithm with a small group of book enthusiasts.

## Acknowledgments
* This project was inspired by and created for the "Building AI" course by Reaktor Innovations and the University of Helsinki.
* Book metadata structures are inspired by the Open Library API community.
* 
