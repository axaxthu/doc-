# main.tsx

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

---

# App.tsx

```tsx
import { Routes, Route } from "react-router-dom";

import Login from "./pages/Login";
import ProtectedRoute from "./routes/ProtectedRoute";
import DashboardLayout from "./layouts/DashboardLayout";

import AdminDashboard from "./pages/admin/AdminDashboard";
import Candidates from "./pages/admin/Candidates";

import CandidateDashboard from "./pages/candidate/CandidateDashboard";

import DiplomatDashboard from "./pages/diplomat/DiplomatDashboard";
import CycleDetails from "./pages/diplomat/CycleDetails";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Login />} />

      <Route element={<ProtectedRoute />}>
        <Route element={<DashboardLayout />}>
          <Route path="/admin" element={<AdminDashboard />} />
          <Route path="/admin/candidates" element={<Candidates />} />

          <Route path="/candidate" element={<CandidateDashboard />} />

          <Route path="/diplomat" element={<DiplomatDashboard />} />
          <Route path="/diplomat/cycle/:id" element={<CycleDetails />} />
        </Route>
      </Route>
    </Routes>
  );
}
```

---

# api/axios.ts

```tsx
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:5000"
});

api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem("token");

    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }

    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

api.interceptors.response.use(
  (response) => {
    return response;
  },
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem("token");
      localStorage.removeItem("role");
      localStorage.removeItem("username");

      window.location.href = "/";
    }

    return Promise.reject(error);
  }
);

export default api;
```

---

# routes/ProtectedRoute.tsx

```tsx
import { Navigate, Outlet } from "react-router-dom";

export default function ProtectedRoute() {
  const token = localStorage.getItem("token");

  return token ? <Outlet /> : <Navigate to="/" />;
}
```

---

# layouts/DashboardLayout.tsx

```tsx
import { Outlet } from "react-router-dom";
import Header from "../components/Header";

export default function DashboardLayout() {
  return (
    <div>
      <Header />
      <Outlet />
    </div>
  );
}
```

---

# components/Header.tsx

```tsx
import { useNavigate } from "react-router-dom";

export default function Header() {
  const navigate = useNavigate();

  const username = localStorage.getItem("username");
  const role = localStorage.getItem("role");

  function handleLogout() {
    localStorage.removeItem("token");
    localStorage.removeItem("role");
    localStorage.removeItem("username");

    navigate("/");
  }

  return (
    <header
      style={{
        display: "flex",
        justifyContent: "space-between",
        alignItems: "center",
        padding: "20px",
        borderBottom: "1px solid gray"
      }}
    >
      <div>
        <h2>{username}</h2>
        <p>{role}</p>
      </div>

      <button onClick={handleLogout}>Logout</button>
    </header>
  );
}
```

---

# services/authService.ts

```tsx
import api from "../api/axios";

export async function loginUser(data: {
  email: string;
  password: string;
}) {
  const response = await api.post("/login", data);

  return response.data;
}
```

---

# pages/Login.tsx

```tsx
import { useForm } from "react-hook-form";
import { useNavigate } from "react-router-dom";
import { loginUser } from "../services/authService";

interface LoginFormData {
  email: string;
  password: string;
}

export default function Login() {
  const navigate = useNavigate();

  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm<LoginFormData>();

  async function onSubmit(data: LoginFormData) {
    try {
      const response = await loginUser(data);

      localStorage.setItem("token", response.accessToken);
      localStorage.setItem("role", response.role);
      localStorage.setItem("username", response.name);

      if (response.role === "admin") {
        navigate("/admin");
      }

      if (response.role === "candidate") {
        navigate("/candidate");
      }

      if (response.role === "diplomat") {
        navigate("/diplomat");
      }
    } catch (error) {
      console.log(error);
    }
  }

  return (
    <div>
      <h1>Login</h1>

      <form onSubmit={handleSubmit(onSubmit)}>
        <div>
          <input
            type="email"
            placeholder="Email"
            {...register("email", {
              required: "Email is required"
            })}
          />

          {errors.email && <p>{errors.email.message}</p>}
        </div>

        <div>
          <input
            type="password"
            placeholder="Password"
            {...register("password", {
              required: "Password is required",
              minLength: {
                value: 6,
                message: "Minimum 6 characters"
              }
            })}
          />

          {errors.password && <p>{errors.password.message}</p>}
        </div>

        <button type="submit">Login</button>
      </form>
    </div>
  );
}
```

---

# components/DashboardCard.tsx

```tsx
interface DashboardCardProps {
  title: string;
  count: number;
  onClick: () => void;
}

export default function DashboardCard({
  title,
  count,
  onClick
}: DashboardCardProps) {
  return (
    <div
      onClick={onClick}
      style={{
        border: "1px solid gray",
        padding: "20px",
        cursor: "pointer",
        width: "250px"
      }}
    >
      <h2>{title}</h2>
      <h1>{count}</h1>
    </div>
  );
}
```

---

# pages/admin/AdminDashboard.tsx

```tsx
import { useNavigate } from "react-router-dom";
import DashboardCard from "../../components/DashboardCard";

export default function AdminDashboard() {
  const navigate = useNavigate();

  return (
    <div
      style={{
        display: "flex",
        gap: "20px",
        padding: "20px"
      }}
    >
      <DashboardCard
        title="Current Candidates"
        count={25}
        onClick={() => navigate("/admin/candidates")}
      />

      <DashboardCard
        title="Current Diplomates"
        count={12}
        onClick={() => {}}
      />
    </div>
  );
}
```

---

# pages/admin/Candidates.tsx

```tsx
const candidates = [
  {
    id: 1,
    name: "Dr John",
    examScheduled: false
  },
  {
    id: 2,
    name: "Dr Smith",
    examScheduled: true
  }
];

export default function Candidates() {
  function handleScheduleExam(id: number) {
    console.log(id);
  }

  return (
    <div style={{ padding: "20px" }}>
      <h1>Candidates</h1>

      {candidates.map((candidate) => (
        <div
          key={candidate.id}
          style={{
            border: "1px solid gray",
            padding: "20px",
            marginBottom: "10px"
          }}
        >
          <h3>{candidate.name}</h3>

          <p>
            {candidate.examScheduled
              ? "Exam Scheduled"
              : "Exam Not Scheduled"}
          </p>

          {!candidate.examScheduled && (
            <button
              onClick={() => handleScheduleExam(candidate.id)}
            >
              Schedule Exam
            </button>
          )}
        </div>
      ))}
    </div>
  );
}
```

---

# pages/candidate/CandidateDashboard.tsx

```tsx
import { useNavigate } from "react-router-dom";

export default function CandidateDashboard() {
  const navigate = useNavigate();

  const examScheduled = true;
  const paymentCompleted = false;

  function handlePayment() {
    console.log("payment complete");
  }

  function handleAssessmentComplete() {
    localStorage.setItem("role", "diplomat");

    navigate("/diplomat");
  }

  return (
    <div style={{ padding: "20px" }}>
      <h1>Candidate Dashboard</h1>

      {examScheduled ? (
        <div>
          <h3>Exam Scheduled</h3>

          {!paymentCompleted && (
            <button onClick={handlePayment}>
              Complete Payment
            </button>
          )}

          <button onClick={handleAssessmentComplete}>
            Complete Assessment
          </button>
        </div>
      ) : (
        <h3>Waiting For Exam Schedule</h3>
      )}
    </div>
  );
}
```

---

# pages/diplomat/DiplomatDashboard.tsx

```tsx
import { useNavigate } from "react-router-dom";

const cycles = [1, 2, 3];

export default function DiplomatDashboard() {
  const navigate = useNavigate();

  return (
    <div style={{ padding: "20px" }}>
      <h1>Diplomat Dashboard</h1>

      <div
        style={{
          display: "flex",
          gap: "20px"
        }}
      >
        {cycles.map((cycle) => (
          <div
            key={cycle}
            onClick={() =>
              navigate(`/diplomat/cycle/${cycle}`)
            }
            style={{
              border: "1px solid gray",
              padding: "20px",
              cursor: "pointer"
            }}
          >
            <h2>Cycle {cycle}</h2>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

# pages/diplomat/CycleDetails.tsx

```tsx
import { useState } from "react";

export default function CycleDetails() {
  const [cycleData, setCycleData] = useState({
    examPayment: false,
    portalPayment: false,
    certificationPayment: false,
    licenseUpload: false,
    degreeUpload: false,
    mocUpload: false,
    marksheetUpload: false,
    courseProof: false
  });

  const status = "DONE";

  function handleToggle(name: string) {
    setCycleData({
      ...cycleData,
      [name]: true
    });
  }

  function handleSave() {
    console.log(cycleData);
  }

  return (
    <div style={{ padding: "20px" }}>
      <h1>Cycle Details</h1>

      <h2>Status: {status}</h2>

      <div>
        <button
          onClick={() => handleToggle("examPayment")}
        >
          Exam Payment
        </button>

        <button
          onClick={() => handleToggle("portalPayment")}
        >
          Portal Payment
        </button>

        <button
          onClick={() => handleToggle("certificationPayment")}
        >
          Certification Payment
        </button>

        <button
          onClick={() => handleToggle("licenseUpload")}
        >
          License Upload
        </button>

        <button
          onClick={() => handleToggle("degreeUpload")}
        >
          Degree Upload
        </button>

        <button
          onClick={() => handleToggle("mocUpload")}
        >
          MOC Upload
        </button>

        <button
          onClick={() => handleToggle("marksheetUpload")}
        >
          Marksheet Upload
        </button>

        <button
          onClick={() => handleToggle("courseProof")}
        >
          Course Proof
        </button>
      </div>

      <button onClick={handleSave}>
        Save Changes
      </button>
    </div>
  );
}
```
