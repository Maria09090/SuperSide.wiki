import React from 'react';
import Navbar from './navbar';
import Footer from './footer';

function Home() {
   return (
      <>
      <Navbar /><div clssName="body">
          <div className="header-content">
           <div>Home</div><br />
          </div>
      </div>
       <Footer />
      </>
   );  
}

export default Home;

