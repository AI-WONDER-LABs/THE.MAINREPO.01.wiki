import express from "express";
import cors from "cors";
import dotenv from "dotenv";

dotenv.config();
const app = express();
app.use(cors());
app.use(express.json());

import analyzeRoute from "./routes/analyze.js";
import projectsRoute from "./routes/projects.js";
import authRoute from "./routes/auth.js";

app.use("/api/analyze", analyzeRoute);
app.use("/api/projects", projectsRoute);
app.use("/api/auth", authRoute);

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log(`AI Security API running on port ${PORT}`));