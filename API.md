## API Overview

This project provides both REST and GraphQL APIs for interacting with the application. Below is an overview of the available API documentation and schema.

---

### REST API

- The API documentation is written using the OpenAPI specification.
- By default, you can view the REST API documentation using [Swagger UI](http://localhost:3000/api-docs/).

![REST API](https://github.com/user-attachments/assets/d4372140-0116-45ab-a773-5fd9a005a59e)

---

Here's an updated version of your GraphQL schema documentation, incorporating the actual schema you provided:

---

### GraphQL API

The project also supports GraphQL, providing a flexible interface for querying and interacting with website records and crawling nodes. The GraphQL endpoint is accessible via [Ruru](http://localhost:3000/graphiql).

#### GraphQL Schema

This is the actual schema implemented in the project:

```javascript
import {
  GraphQLSchema,
  GraphQLObjectType,
  GraphQLString,
  GraphQLID,
  GraphQLList,
  GraphQLBoolean,
} from "graphql";

// WebPageType definition
export const WebPageType = new GraphQLObjectType({
  name: "WebPage",
  fields: {
    identifier: { type: GraphQLID },
    label: { type: GraphQLString },
    url: { type: GraphQLString },
    regexp: { type: GraphQLString },
    tags: { type: new GraphQLList(GraphQLString) },
    active: { type: GraphQLBoolean },
    periodicity: { type: GraphQLString },
  },
});

// NodeType definition
export const NodeType = new GraphQLObjectType({
  name: "Node",
  fields: () => ({
    id: { type: GraphQLID },
    title: { type: GraphQLString },
    url: { type: GraphQLString },
    crawlTime: { type: GraphQLString },
    links: { type: new GraphQLList(NodeType) },
    owner: { type: WebPageType },
  }),
});

// GraphQL Schema definition
export const schema = new GraphQLSchema({
  query: new GraphQLObjectType({
    name: "Query",
    fields: {
      websites: {
        type: new GraphQLList(WebPageType),
        resolve: async (_, __, { model }) => {
          const records = await model.getAllWebsiteRecords();
          return records.map((record) => ({
            identifier: record.id,
            label: record.label,
            url: record.url,
            regexp: record.boundaryRegExp,
            tags: record.tags,
            active: record.isActive,
            periodicity: record.periodicity,
          }));
        },
      },
      nodes: {
        type: new GraphQLList(NodeType),
        args: {
          webPages: { type: new GraphQLList(GraphQLID) },
        },
        resolve: async (_, { webPages }, { model }) => {
          const nodes = await model.getNodesByWebPageIds(webPages);
          return nodes;
        },
      },
    },
  }),
});
```

#### Key Types

- **`WebPage` Type**: Represents a website configuration, including the identifier, label, URL, and other metadata like tags, regular expressions, and activity status.
- **`Node` Type**: Represents a node in the crawl process, including the title, URL, crawl time, links to other nodes, and the associated web page.

#### Queries

- **`websites`**: Retrieves a list of all websites defined in the system.
  ```graphql
  query {
    websites {
      identifier
      label
      url
      regexp
      tags
      active
      periodicity
    }
  }
  ```

- **`nodes`**: Retrieves nodes (crawl results) associated with specific web pages, based on their IDs.
  ```graphql
  query {
    nodes(webPages: ["<WebPageID1>", "<WebPageID2>"]) {
      id
      title
      url
      crawlTime
      links {
        title
        url
      }
      owner {
        label
        url
      }
    }
  }
  ```

---

This schema allows efficient querying of website records and crawl results, making it easy to manage and visualize data in the application. Let me know if you need any further clarifications or modifications!