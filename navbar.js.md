import { Link, NavLink } from 'react-router-dom';
import React, { useState } from 'react';
import Login from './login';
import '../style/navbar.css';

const Navbar = () => {
    const [showLogin, setShowLogin] = useState(false);
    
    return (
        <nav className="navbar">
            <div className='container'>
                <Link to='/' target="home" className="brand-name">Hjemmeside</Link>
                <ul className='main-menu'>
                    <li onClick="menu-abute" className="tab-menu-1">
                        <NavLink to='/abute'>
                            <span className="main_menu_text">Om</span>
                         </NavLink>
                    </li>
                    <li className="tab-menu-2">
                            <button id="myBtn" onClick={() => setShowLogin(true)}>Logg Inn</button>
                            {showLogin && (
                                <div className='modal'>
                                    <Login onClose={() => setShowLogin(false)} />
                                </div>
                            )}
                    </li>
                </ul>
            </div>
        </nav>
    ); 
}

export default Navbar;