# GraphQL Game Review API

A GraphQL API server built with Apollo Server for managing game reviews, games, and authors. This project demonstrates GraphQL fundamentals including queries, mutations, type definitions, and relational data handling.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [GraphQL Schema](#graphql-schema)
- [API Examples](#api-examples)
- [Project Structure](#project-structure)

## 🎯 Overview

This is a learning project that implements a GraphQL API for a game review system. It allows users to query games, authors, and reviews, with full CRUD operations for games through GraphQL mutations. The data relationships are properly modeled, allowing nested queries to fetch related data efficiently.

## ✨ Features

- **Query Operations:**
  - Fetch all games, reviews, and authors
  - Query individual items by ID
  - Nested queries with relational data (e.g., fetch a game with all its reviews)

- **Mutation Operations:**
  - Add new games
  - Update existing games
  - Delete games

- **Type System:**
  - Strongly typed schema with custom types (Game, Review, Author)
  - Input types for mutations
  - Required and optional fields

- **Relational Data:**
  - Games have multiple reviews
  - Authors have multiple reviews
  - Reviews are linked to both games and authors

## 🛠️ Tech Stack

- **Node.js** - Runtime environment
- **Apollo Server** (v5.2.0) - GraphQL server implementation
- **GraphQL** (v16.12.0) - Query language
- **ES Modules** - Modern JavaScript module system

## 📦 Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd graphql
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm start
```

The server will start at `http://localhost:4000`

## 🚀 Usage

Once the server is running, navigate to `http://localhost:4000` in your browser to access Apollo Server's GraphQL Playground where you can execute queries and mutations.

## 📐 GraphQL Schema

### Types

**Game**

```graphql
type Game {
  id: ID!
  title: String!
  platform: [String!]!
  reviews: [Review!]
}
```

**Review**

```graphql
type Review {
  id: ID!
  rating: Int!
  content: String!
  game: Game!
  author: Author!
}
```

**Author**

```graphql
type Author {
  id: ID!
  name: String!
  verified: Boolean!
  reviews: [Review!]
}
```

### Queries

- `games: [Game]` - Get all games
- `game(id: ID!): Game` - Get a single game by ID
- `reviews: [Review]` - Get all reviews
- `review(id: ID!): Review` - Get a single review by ID
- `authors: [Author]` - Get all authors
- `author(id: ID!): Author` - Get a single author by ID

### Mutations

- `addGame(game: AddGameInput!): Game` - Add a new game
- `editGame(id: ID!, edits: EditGameInput!): Game` - Update an existing game
- `deleteGame(id: ID!): [Game]` - Delete a game and return remaining games

### Input Types

**AddGameInput**

```graphql
input AddGameInput {
  title: String!
  platform: [String!]
}
```

**EditGameInput**

```graphql
input EditGameInput {
  title: String
  platform: [String]
}
```

## 💡 API Examples

### Query Examples

**Fetch all games:**

```graphql
query {
  games {
    id
    title
    platform
  }
}
```

**Fetch a game with its reviews:**

```graphql
query {
  game(id: "1") {
    title
    platform
    reviews {
      rating
      content
      author {
        name
      }
    }
  }
}
```

**Fetch a review with related game and author:**

```graphql
query {
  review(id: "1") {
    rating
    content
    game {
      title
      platform
    }
    author {
      name
      verified
    }
  }
}
```

**Fetch an author with their reviews:**

```graphql
query {
  author(id: "1") {
    name
    verified
    reviews {
      rating
      content
      game {
        title
      }
    }
  }
}
```

### Mutation Examples

**Add a new game:**

```graphql
mutation {
  addGame(game: { title: "Hogwarts Legacy", platform: ["PS5", "Xbox", "PC"] }) {
    id
    title
    platform
  }
}
```

**Update a game:**

```graphql
mutation {
  editGame(
    id: "1"
    edits: {
      title: "Zelda: Tears of the Kingdom - Special Edition"
      platform: ["Switch"]
    }
  ) {
    id
    title
    platform
  }
}
```

**Delete a game:**

```graphql
mutation {
  deleteGame(id: "1") {
    id
    title
  }
}
```

## 📁 Project Structure

```
graphql/
│
├── _db.js          # Mock database with sample data (games, authors, reviews)
├── index.js        # Server setup and resolvers
├── schema.js       # GraphQL type definitions
├── package.json    # Project dependencies and scripts
└── README.md       # Project documentation
```

### File Descriptions

- **\_db.js**: Contains in-memory mock data for games, authors, and reviews
- **index.js**: Main server file that sets up Apollo Server with resolvers for all queries and mutations
- **schema.js**: Defines the GraphQL schema with types, queries, mutations, and input types
- **package.json**: Manages project dependencies and npm scripts

## 📝 Notes

- This project uses an in-memory data store (\_db.js) for simplicity. Data will reset when the server restarts.
- The project uses ES modules (`"type": "module"` in package.json)
- Uses `nodemon` for development with auto-restart on file changes
- Game IDs are randomly generated when adding new games

## 🔮 Future Enhancements

Potential improvements for this project:

- Add mutations for reviews and authors
- Implement pagination for large datasets
- Add authentication and authorization
- Integrate with a real database (MongoDB, PostgreSQL)
- Add input validation and error handling
- Implement subscriptions for real-time updates
- Add filtering and sorting capabilities

## 📚 Learning Resources

This project covers:

- GraphQL basics (queries, mutations, types)
- Apollo Server setup and configuration
- Resolver functions and context
- Nested queries and relational data
- Input types and validation
- GraphQL schema design

---

**Happy Coding! 🚀**
