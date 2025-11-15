# utils
📦 PROJECT STRUCTURE
src/
  data.js
  List.jsx
  Card.jsx
  Home.jsx
  Details.jsx
  App.jsx
  main.jsx
  index.css

🔥 1. main.jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import { BrowserRouter } from "react-router-dom";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);

🔥 2. App.jsx
import { Routes, Route } from "react-router-dom";
import Home from "./Home";
import Details from "./Details";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/item/:id" element={<Details />} />
    </Routes>
  );
}

🔥 3. data.js (Generate 1M records)
export function generateData(n = 500000) {
  const arr = new Array(n);
  const status = ["Todo", "In Progress", "Done"];
  const priority = ["Low", "Medium", "High"];

  for (let i = 0; i < n; i++) {
    arr[i] = {
      id: i + 1,
      title: "Task " + (i + 1),
      status: status[i % 3],
      priority: priority[i % 3],
      desc: "Sample description for item " + (i + 1),
    };
  }
  return arr;
}


(500k is enough; 1M also works but slower for search)

🔥 4. Card.jsx
import { Link } from "react-router-dom";

export default function Card({ item }) {
  return (
    <Link to={`/item/${item.id}`} className="card">
      <h3>{item.title}</h3>
      <p>Status: {item.status}</p>
      <p>Priority: {item.priority}</p>
    </Link>
  );
}

🔥 5. List.jsx (Virtualized)
import { FixedSizeList as List } from "react-window";
import Card from "./Card";

export default function VirtualList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      <Card item={items[index]} />
    </div>
  );

  return (
    <List
      height={600}
      itemCount={items.length}
      itemSize={120}
      width="100%"
    >
      {Row}
    </List>
  );
}

🔥 6. Home.jsx (search, sort, filter — NO utils)
import { useEffect, useState } from "react";
import { generateData } from "./data";
import VirtualList from "./List";

export default function Home() {
  const [data, setData] = useState([]);
  const [shown, setShown] = useState([]);

  useEffect(() => {
    const d = generateData();
    setData(d);
    setShown(d);
  }, []);

  const handleSearch = (v) => {
    if (!v) return setShown(data);
    v = v.toLowerCase();
    setShown(data.filter((x) => x.title.toLowerCase().includes(v)));
  };

  const handleSort = (key) => {
    if (!key) return setShown(data);
    setShown([...shown].sort((a, b) => (a[key] > b[key] ? 1 : -1)));
  };

  const handleFilter = (v) => {
    if (!v) return setShown(data);
    setShown(data.filter((x) => x.status === v));
  };

  return (
    <div style={{ padding: 20 }}>
      <h2>Dashboard</h2>

      <div style={{ display: "flex", gap: 10, marginBottom: 20 }}>
        <input
          placeholder="Search..."
          onChange={(e) => handleSearch(e.target.value)}
        />

        <select onChange={(e) => handleSort(e.target.value)}>
          <option value="">Sort</option>
          <option value="title">Title</option>
          <option value="priority">Priority</option>
        </select>

        <select onChange={(e) => handleFilter(e.target.value)}>
          <option value="">Filter</option>
          <option value="Todo">Todo</option>
          <option value="In Progress">In Progress</option>
          <option value="Done">Done</option>
        </select>
      </div>

      <VirtualList items={shown} />
    </div>
  );
}

🔥 7. Details.jsx
import { useParams } from "react-router-dom";
import { generateData } from "./data";

const DATA = generateData(); // same data recreated

export default function Details() {
  const { id } = useParams();
  const item = DATA.find((x) => x.id === Number(id));

  if (!item) return <h2>Not Found</h2>;

  return (
    <div style={{ padding: 20 }}>
      <h1>{item.title}</h1>
      <p>Status: {item.status}</p>
      <p>Priority: {item.priority}</p>
      <p>{item.desc}</p>
    </div>
  );
}

🔥 8. index.css
body {
  margin: 0;
  font-family: Arial;
}

.card {
  border: 1px solid #ddd;
  padding: 12px;
  margin: 4px;
  border-radius: 6px;
  display: block;
  text-decoration: none;
  color: black;
  background: white;
}

.card:hover {
  background: #f2f2f2;
}

input, select {
  padding: 8px;
}
