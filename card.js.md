import React, { useRef, useState } from 'react';
import NavBar from './navbar';
import Footer from './footer';
import '../style/route2.css';

function ImageCard({ src }) {
    if (!src) return null;

    return (
        <div className="image-card">
            <img src={src} alt="Uploaded Preview" />
        </div>
    );
}

function FileInput({ onFileSelect }) {
    const fileInputRef = useRef(null);

    const handleFileChange = (event) => {
        const file = event.target.files[0];
        if (file) {
            const reader = new FileReader();
            reader.onloadend = () => {
                onFileSelect(reader.result);
            };
            reader.readAsDataURL(file);
        }
    };

    return (
        <div>
            <input
               type="file" 
               ref={fileInputRef}  
               onChange={handleFileChange}
            />
            <button onClick={() => fileInputRef.current.click()}>
                Velg projects
            </button>
        </div>
    );
}

function UploadComponent() {
    const [imageSrc, setImageSrc] = useState(null);

    const handleUploadClick = () => {
        if (imageSrc) {
            uploadFile(imageSrc);
        } else {
            alert('Please select a file first.');
        }
    };

    return (
           <><NavBar /><div className="body">
                <div className='prosjekt'>Projects</div>
                <p className='text'>Her kan du laste opp dine egne prosjekter.</p>
                <p className='text'>Trykk på "Velg projects" for å laste opp.</p>
                <ImageCard szrc={imageSrc} />
                <FileInput onFileSelect={setImageSrc} />
                <div className='buttton-content'>
                <button className='button1' onClick={handleUploadClick}>1. Mitt prosjekt</button>
                <button className='button2' onClick={handleUploadClick}>2. Mitt prosjekt</button>
                <button className='button3' onClick={handleUploadClick}>3. Mitt prosjekt</button>
                </div>
                </div>
             <Footer />
           </>
           );
}

const uploadFile = (file) => {
}

export default UploadComponent;