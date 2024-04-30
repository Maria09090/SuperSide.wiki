import { useLocation } from 'react-router-dom';
import React, { useState, useEffect } from 'react';
import { BrowserRouter as Routes, Route, useNavigate } from 'react-router-dom';
import { CookiesProvider } from 'react-cookie';
import NavBar from './js.files/navbar';
import Footer from './js.files/footer';
import Login from './js.files/loggin';
import Home from './js.files/home';
import KontaktComponent from './js.files/kontakt';
import Om from './js.files/om';
import Salg from './js.files/salg';
import Profil from './js.files/profil';
//import PayCard from './payCard'; 

function Content() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const location = useLocation();
  
  const navigate = useNavigate();
  
  useEffect(() => {
    if (isAuthenticated && location.pathname === '/login') {
      navigate('/');
    }
}, [isAuthenticated, location, navigate]);


  return (
    <>
      {isAuthenticated && <NavBar />}
      <CookiesProvider>
        <Routes>
        <Route path="/loggin" element={<Login onLoginSuccess={() => setIsAuthenticated(true)} />} />
        <Route path="/om" element={<Om />} />
        <Route path="/profil" element={<Profil />} />
        <Route path="/" element={<Home />} />
        <Route path="/Kontakt" element={<KontaktComponent />} />
        <Route path="/salg" element={<Salg />} />
      </Routes>
      </CookiesProvider>
      
      {isAuthenticated && <Footer />}
    </>
  );
}

export default Content;
