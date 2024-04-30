import React, { useState } from "react";
import { useNavigate } from "react-router-dom";

function Login() {
    const [username, setUsername] = useState('');
    const [password, setPassword] = useState('');
    const [message, setMassage] = useState('');
    const navigate = useNavigate();

    const handleLogin = () => {
        if (username === 'admin' && password === 'password123') {
            onclose();
            navigate('/');
        } else {
            setMassage('Invalid credentials. Please try again');
        }
};
 
return (
    <div className='login-body' style={{
        textAlign: 'center',
        marginTop: '50px',
    }}>
    <h1>Login</h1>
    <input
    type="text"
    placeholder="Username"
    value={username}
    onChange={(e) => setUsername(e.target.value)}
    />
    <br />
    <input
    type="password"
    placeholder="Enter Password"
    value={password}
    onChange={(e) => setPassword(e.target.value)}
    />
    <br />
    <button onClick={handleLogin}>Login</button>
    {message && <p>{message}</p>}
    <button onClick={onclose}></button>
    </div>
);
}

export default Login;