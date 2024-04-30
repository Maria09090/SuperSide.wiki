import React from 'react';
import Navbar from './navbar';
import Footer from './footer';
import './istockphoto.jpg';

function Konto() {
   return (
      <>
      <Navbar /><div clssName="body">
          <div className="header-content">
           <div>Kontoen din</div><br />
           <img src="istockphoto.jpg"></img>
          </div>
      </div>
       <Footer />
      </>
   );  
}

export default Konto;