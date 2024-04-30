import NavBar from './navbar';
import Footer from './footer';

const Om = () => {
    return (
        
           <><NavBar /><div className='body'>
            <main>
                <section>
                    <h1 className='tit'>Om</h1><br />
                    <p className='text'>Dette er en leketøys butikk.</p><br />
                </section>
                <section>
                    <h2 className='text'> Hei </h2><br />
                    <p className='text'>Håper den er bra.</p><br /><br />
                </section>
                <section>
                    <p className='text'>Takk for meg!</p>
                </section>
            </main>
            </div>
            <Footer/></>
    );    
};

export default Om;