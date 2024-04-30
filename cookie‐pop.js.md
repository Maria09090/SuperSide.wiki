import React from "react";
import { useCookies } from "react-cookie";


const CookiePop = ({ onAccept }) => {
    const [cookies, setCookie] = useCookies(["coockieAccept"]);

    const handleAcceptCookie = () => {
        setCookie("coockieAccept", true, { path: "konto", sameSite: "none", secure: true });
        if (onAccept) {
            onAccept();
        };
    };

    return (
        <div>
            <p>denne siden bruker cookies</p>
            <button onClick={handleAcceptCookie}>accept</button>
        </div>
    );
};

export default CookiePop;
