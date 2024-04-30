import React, { useState, useEffect } from "react";
import { BrowserRouter as Routes, Route, useNavigate, BrowserRouter } from "react-router-dom";
import { CookiesProvider } from "react-cookie";
import Navbar from "./component/navbar";
import Footer from "./component/footer";
import Home from "./component/home";
import Login from "./component/login";
import Abute from "./component/abute";

function Content() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const navigate = useNavigate();

  useEffect(() => {
    if (isAuthenticated && window.location.pathname === "/cokieconsent") {
      navigate("/");
    }
  }, [isAuthenticated, navigate]);

  return (
      <BrowserRouter>
      <CookiesProvider>
      {isAuthenticated && <Navbar />}
       <Routes>
         <Route path="/" element={<Home />} />
         <Route path="/login" element={<Login onLoginSuccess={() => setIsAuthenticated(true)} />} />
         <Route path="/abute" element={<Abute />} />
       </Routes>
     {isAuthenticated && <Footer />}
     </CookiesProvider>
     </BrowserRouter>
  );
}

export default Content;
