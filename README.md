import React, { useState } from "react";

// Reusable Book component
const Book = ({ title, author, onRemove }) => (
  <div className="flex justify-between items-center bg-gray-100 p-3 rounded-xl mb-2 shadow">
    <div>
      <h3 className="font-semibold">{title}</h3>
      <p className="text-sm text-gray-600">by {author}</p>
    </div>
    <button
      onClick={onRemove}
      className="px-3 py-1 bg-red-500 text-white rounded-lg hover:bg-red-600"
    >
      Remove
    </button>
  </div>
);

// Main Library component
const Library = () => {
  const [books, setBooks] = useState([
    { id: 1, title: "The Great Gatsby", author: "F. Scott Fitzgerald" },
    { id: 2, title: "To Kill a Mockingbird", author: "Harper Lee" },
    { id: 3, title: "1984", author: "George Orwell" },
  ]);

  const [search, setSearch] = useState("");
  const [newBook, setNewBook] = useState({ title: "", author: "" });

  // Filter books based on search
  const filteredBooks = books.filter(
    (book) =>
      book.title.toLowerCase().includes(search.toLowerCase()) ||
      book.author.toLowerCase().includes(search.toLowerCase())
  );

  // Add book
  const addBook = () => {
    if (newBook.title.trim() && newBook.author.trim()) {
      setBooks([
        ...books,
        { id: Date.now(), title: newBook.title, author: newBook.author },
      ]);
      setNewBook({ title: "", author: "" });
    }
  };

  // Remove book
  const removeBook = (id) => {
    setBooks(books.filter((book) => book.id !== id));
  };

  return (
    <div className="max-w-lg mx-auto p-6">
      <h1 className="text-2xl font-bold mb-4 text-center">📚 Library Manager</h1>

      {/* Search Bar */}
      <input
        type="text"
        placeholder="Search by title or author..."
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        className="w-full p-2 mb-4 border rounded-lg"
      />

      {/* Add Book Form */}
      <div className="flex gap-2 mb-4">
        <input
          type="text"
          placeholder="Book Title"
          value={newBook.title}
          onChange={(e) => setNewBook({ ...newBook, title: e.target.value })}
          className="flex-1 p-2 border rounded-lg"
        />
        <input
          type="text"
          placeholder="Author"
          value={newBook.author}
          onChange={(e) => setNewBook({ ...newBook, author: e.target.value })}
          className="flex-1 p-2 border rounded-lg"
        />
        <button
          onClick={addBook}
          className="px-4 py-2 bg-green-500 text-white rounded-lg hover:bg-green-600"
        >
          Add
        </button>
      </div>

      {/* Books List */}
      <div>
        {filteredBooks.length > 0 ? (
          filteredBooks.map((book) => (
            <Book
              key={book.id}
              title={book.title}
              author={book.author}
              onRemove={() => removeBook(book.id)}
            />
          ))
        ) : (
          <p className="text-gray-500 text-center">No books found.</p>
        )}
      </div>
    </div>
  );
};

export default Library;
