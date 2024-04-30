import React from "react";
import { Link } from "react-router-dom";

const Footer = () => {
  return (
    <footer className="footer">
      <div className="container">
        <div className="footer-content">
          <div className="footer-content-brand">
            <Link to="/" className="footer-brand">
              Hjemmeside
            </Link>
          </div>
          <div className="social-media-wrap">
            <div className="footer-content-items">
                <h1>Om oss</h1>
             </div>
          </div>
          </div>
        </div>
    </footer>
    );
}

export default Footer;