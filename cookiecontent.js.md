import React from "react";
import { useCookies } from "react-cookie";
import CookieConsent from "./sti/til/CookieConsent"; // Endre stien til riktig import for CookieConsent


function App({ Component, pageProps }) {
    const [cookies] = useCookies(['cookieConsent']);
    
    return (
        <>
        <head>
            <meta charSet="utf-8" />
            <meta name="viewport" content="width=device-width" />
            <link rel="./istockphoto.jpg" href="./istockphoto.jpg" />
        </head>
        <Component {...pageProps} />
        {!cookies.cookieConsent && <CookieConsent />}
        </>
    );
}

// App.getInitialProps = async () => {
//     // Logikk her hvis nødvendig for Next.js
// };

export default App;