# ## ### <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mamerto Felizarta Space</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background: #333;
            color: #fff;
            padding: 20px;
            text-align: center;
        }
        nav {
            display: flex;
            justify-content: center;
            background: #444;
            padding: 10px 0;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }
        nav a:hover {
            color: #ddd;
        }
        main {
            padding: 20px;
        }
        section {
            margin-bottom: 20px;
        }
### ##         footer {
### ##             background: #333;
            color: white;
            text-align: center;
            padding: 10px 0;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>
    <header>
        <h1>Mamerto Felizarta</h1>
        <p>Welcome to my digital portfolio</p>
    </header>
    <nav>
        <a href="#Home">Home</a>
        <a href="#autobiography">Autobiography</a>
        <a href="#article">article</a>
        <a href="#blog">blog</a>
        <a href="#form">form</a>
    </nav>
    <main>
        <section id="autobiography">
            <h2>About Me</h2>
            <p>Hello! My name is Mamerto Felizarta. I am passionate about technology, coding, and web development.</p>
        </section>
        <section id="Article">
            <h2>Article</h2>
            <ul>
                sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

def detect_plagiarism(documents):
    """
    Detects plagiarism among a list of documents using cosine similarity.

    Parameters:
    documents (list): List of text documents.

    Returns:
    list: Pairwise similarity scores between documents.
    """
    # Convert the documents into TF-IDF features
    vectorizer = TfidfVectorizer()
    tfidf_matrix = vectorizer.fit_transform(documents)

    # Compute cosine similarity between documents
    similarity_matrix = cosine_similarity(tfidf_matrix)

    return similarity_matrix

# Example usage
if _name_ == "_main_":
    # Sample documents
    documents = [
        "Plagiarism is the act of using someone else's work without permission.",
        "Using someone else's work without giving credit is called plagiarism.",
        "Plagiarism is a serious academic offense.",
        "This is an entirely unique document with no relation to others."
    ]
    
    similarity_scores = detect_plagiarism(documents)
    
    print("Pairwise Similarity Scores:")
    for i in range(len(documents)):
        for j in range(i + 1, len(documents)):
            print(f"Document {i + 1} vs Document {j + 1}: {similarity_scores

        </section>
        <section id="contact">
            <h2>Contact Me</h2>
            <p>Email: <a href="mailto:mertfelizarta17@gmail.com@example.com">mertfekizarta17@example.com</a></p>
        </section>
    </main>
    <footer>
        <p>&copy; 
Sorsogon College of Criminology Inc.
3928 Rizal St. Sorsogon City, Sorsogon
S.Y. 2024-2025
Author:Mamerto Felizarta
Year and Section: II- Alpha
All rights reserved.</p>
    </footer>
</body>
</html>
Sent 3h ago

