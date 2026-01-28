<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Advice Fee Assessor</title>
    
    <!-- 1. Fonts: Inter (Professional Financial Standard) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- 2. Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- 3. React Engine -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                fontFamily: {
                    sans: ['Inter', 'sans-serif'],
                },
                extend: {
                    colors: {
                        brand: {
                            900: '#064e3b', // Dark Emerald (Trust)
                            800: '#065f46',
                            700: '#047857',
                            100: '#d1fae5',
                            50: '#ecfdf5',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body { background-color: #f8fafc; font-family: 'Inter', sans-serif; }
        
        input[type=range] {
            -webkit-appearance: none;
            background: transparent;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 18px;
            width: 18px;
            border-radius: 50%;
            background: #064e3b;
            margin-top: -7px;
            cursor: pointer;
            box-shadow: 0 1px 3px rgba(0,0,0,0.2);
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 4px;
            background: #cbd5e1;
            border-radius: 2px;
        }
    </style>
</head>
<body>

    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;
        
        // --- ICONS (Crash-Proof Native SVGs) ---
        const Icon = ({ path, className = "w-4 h-4" }) => (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
                {path}
            </svg>
        );

        const paths = {
            scale: (<><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/></>),
            doc: (<><path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"/><polyline points="14 2 14 8 20 8"/></>),
            check: <polyline points="20 6 9 17 4 12"/>,
            alert: (<><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></>),
            link: (<><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/></>),
            user: (<><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></>),
            building: (<><rect width="16" height="20" x="4" y="2" rx="2" ry="2"/><path d="M9 22v-4h6v4"/></>),
            calc: (<><rect width="16" height="20" x="4" y="2" rx="2"/><line x1="8" x2="16" y1="6" y2="6"/><line x1="16" x2="16" y1="14" y2="18"/><path d="M16 10h.01"/><path d="M12 10h.01"/><path d="M8 10h.01"/><path d="M12 14h.01"/><path d="M8 14h.01"/><path d="M12 18h.01"/><path d="M8 18h.01"/></>)
        };

        const Page = () => {
            // --- STATE ---
            const [activeTab, setActiveTab] = useState('calculator'); 
            const [adviceDate, setAdviceDate] = useState(new Date().toISOString().split('T')[0]);
            
            // Details
            const [clientName, setClientName] = useState('');
            const [clientEmail, setClientEmail] = useState('');
            const [adviserName, setAdviserName] = useState('');
            const [adviserEmail, setAdviserEmail] = useState('');
            const [adviserAFSL, setAdviserAFSL] = useState('');
            const [adviserQTRP, setAdviserQTRP] = useState(true);
            
            // Financials
            const [totalFee, setTotalFee] = useState(5500);
            const [clientTaxRate, setClientTaxRate] = useState(0.345);
            
            // Portions
            const [invPortion, setInvPortion] = useState(40);
            const [taxPortion, setTaxPortion] = useState(20);
            const [insPortion, setInsPortion] = useState(30);
            const [superPortion, setSuperPortion] = useState(10);
            
            // Results
            const [results, setResults] = useState({ deductible: 0, taxSaving: 0, netCost: 0, breakdown: {} });

            // --- CALCULATOR ---
            useEffect(() => {
                const invAmt = totalFee * (invPortion / 100);
                const taxAmt = totalFee * (taxPortion / 100);
                const insAmt = totalFee * (insPortion / 100);
                const superAmt = totalFee * (superPortion / 100);

                // TD 2024/7 Logic
                const deductibleInv = invAmt * 0.60; 
                const deductibleTax = adviserQTRP ? taxAmt : 0;
                const deductibleIns = insAmt * 0.30; 

                const totalDeductible = deductibleInv + deductibleTax + deductibleIns;
                const taxBack = totalDeductible * clientTaxRate;

                setResults({
                    deductible: totalDeductible,
                    taxSaving: taxBack,
                    netCost: totalFee - taxBack,
                    breakdown: {
                        inv: { total: invAmt, ded: deductibleInv },
                        tax: { total: taxAmt, ded: deductibleTax },
                        ins: { total: insAmt, ded: deductibleIns },
                        super: { total: superAmt, ded: 0 }
                    }
                });
            }, [totalFee, invPortion, taxPortion, insPortion, superPortion, clientTaxRate, adviserQTRP]);

            const totalPortion = invPortion + taxPortion + insPortion + superPortion;

            // --- GENERATORS ---
            const generateInvoice = () => {
                return `TAX INVOICE / FEE SCHEDULE
Date: ${new Date().toLocaleDateString('en-AU')}

ADVISER
Name: ${adviserName || '[Adviser]'} | AFSL: ${adviserAFSL || '[AFSL]'}
Email: ${adviserEmail || ''}

CLIENT
To: ${clientName || '[Client]'}

FEES (Ex GST)
----------------------------------------
1. Investment Strategy:      $${results.breakdown.inv?.total.toLocaleString()}
2. Tax (Financial) Advice:   $${results.breakdown.tax?.total.toLocaleString()}
3. Risk Protection:          $${results.breakdown.ins?.total.toLocaleString()}
4. Superannuation:           $${results.breakdown.super?.total.toLocaleString()}
----------------------------------------
TOTAL ADVICE FEE:            $${totalFee.toLocaleString()}
----------------------------------------
`.trim();
            };

            const generateFileNote = () => {
                return `COMPLIANCE FILE NOTE: FEE APPORTIONMENT
Authority: ATO TD 2024/7
Client: ${clientName} | Date: ${adviceDate}
Adviser: ${adviserName} (QTRP: ${adviserQTRP ? 'Yes' : 'No'})

1. APPORTIONMENT LOGIC
Total Fee: $${totalFee.toLocaleString()} allocated by time/complexity.

A. Investment (${invPortion}%) -> $${results.breakdown.inv?.ded.toLocaleString()} Deductible
   - Ongoing management of income assets (s8-1).

B. Tax Advice (${taxPortion}%) -> $${results.breakdown.tax?.ded.toLocaleString()} Deductible
   - ${adviserQTRP ? 'Deductible (s25-5, QTRP Registered).' : 'Not Deductible (Not QTRP).'}

C. Insurance (${insPortion}%) -> $${results.breakdown.ins?.ded.toLocaleString()} Deductible
   - Income Protection portion (Revenue Nature).

D. Super (${superPortion}%) -> $0 Deductible
   - Private/Capital Nature.

2. SUMMARY
Total Deductible: $${results.deductible.toLocaleString()}
Net Cost (Est): $${results.netCost.toLocaleString()}
`.trim();
            };

            const download = (name, text) => {
                const link = document.createElement("a");
                link.href = URL.createObjectURL(new Blob([text], {type: 'text/plain'}));
                link.download = name;
                document.body.appendChild(link);
                link.click();
            };

            return (
                <div className="min-h-screen flex flex-col items-center py-8 px-4 max-w-5xl mx-auto">
                    
                    {/* DISCLAIMER */}
                    <div className="w-full bg-slate-100 border-l-4 border-slate-400 p-3 mb-6 text-xs text-slate-500 flex items-center gap-2 rounded-r">
                        <Icon path={paths.alert} className="w-4 h-4" />
                        <span><strong>DISCLAIMER:</strong> Estimation only. Not tax advice. Clients must consult a registered tax agent.</span>
                    </div>

                    {/* HEADER */}
                    <header className="w-full flex justify-between items-end mb-8 border-b border-slate-200 pb-6">
                        <div>
                            <h1 className="text-3xl font-bold text-brand-900 tracking-tight flex items-center gap-3">
                                <Icon path={paths.scale} className="w-8 h-8" />
                                Advice Fee Assessor
                            </h1>
                            <p className="text-slate-500 mt-1 font-medium text-sm">TD 2024/7 Compliance Tool</p>
                        </div>
                        <div className="flex bg-slate-100 p-1 rounded-lg">
                             <button onClick={() => setActiveTab('calculator')} className={`flex items-center gap-2 px-4 py-2 rounded-md text-sm font-medium transition ${activeTab === 'calculator' ? 'bg-white text-brand-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'}`}>
                                <Icon path={paths.calc} /> Calculator
                             </button>
                             <button onClick={() => setActiveTab('documents')} className={`flex items-center gap-2 px-4 py-2 rounded-md text-sm font-medium transition ${activeTab === 'documents' ? 'bg-white text-brand-900 shadow-sm' : 'text-slate-500 hover:text-slate-700'}`}>
                                <Icon path={paths.doc} /> Documents
                             </button>
                        </div>
                    </header>

                    {activeTab === 'calculator' ? (
                        <div className="w-full grid grid-cols-1 lg:grid-cols-12 gap-8 animate-fade-in">
                            
                            {/* LEFT PANEL */}
                            <div className="lg:col-span-7 space-y-6">
                                
                                {/* Details Card */}
                                <section className="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                                    <div className="grid grid-cols-2 gap-4">
                                        <div className="col-span-2 border-b border-slate-100 pb-4 mb-4">
                                            <h3 className="text-xs font-bold text-slate-400 uppercase mb-3 flex items-center gap-2"><Icon path={paths.user}/> Client Details</h3>
                                            <div className="grid grid-cols-2 gap-4">
                                                <input type="text" value={clientName} onChange={e => setClientName(e.target.value)} className="w-full px-3 py-2 border rounded-lg text-sm outline-none focus:border-brand-900" placeholder="Client Name" />
                                                <input type="text" value={clientEmail} onChange={e => setClientEmail(e.target.value)} className="w-full px-3 py-2 border rounded-lg text-sm outline-none focus:border-brand-900" placeholder="Client Email" />
                                            </div>
                                        </div>
                                        <div className="col-span-2">
                                            <h3 className="text-xs font-bold text-slate-400 uppercase mb-3 flex items-center gap-2"><Icon path={paths.building}/> Adviser Details</h3>
                                            <div className="grid grid-cols-3 gap-3">
                                                <input type="text" value={adviserName} onChange={e => setAdviserName(e.target.value)} className="w-full px-3 py-2 border rounded-lg text-sm outline-none focus:border-brand-900" placeholder="Adviser Name" />
                                                <input type="text" value={adviserAFSL} onChange={e => setAdviserAFSL(e.target.value)} className="w-full px-3 py-2 border rounded-lg text-sm outline-none focus:border-brand-900" placeholder="AFSL No." />
                                                <label className={`flex items-center justify-center gap-2 border rounded-lg cursor-pointer transition ${adviserQTRP ? 'bg-brand-50 border-brand-200 text-brand-900' : 'bg-slate-50 border-slate-200 text-slate-400'}`}>
                                                    <input type="checkbox" checked={adviserQTRP} onChange={e => setAdviserQTRP(e.target.checked)} className="hidden" />
                                                    <span className="text-xs font-bold select-none">{adviserQTRP ? 'QTRP Active' : 'Not QTRP'}</span>
                                                </label>
                                            </div>
                                        </div>
                                    </div>
                                </section>

                                {/* Fees & Apportionment */}
                                <section className="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                                    <div className="grid grid-cols-2 gap-4 mb-6">
                                        <div>
                                            <label className="text-xs font-bold text-slate-400 uppercase">Total Fee</label>
                                            <div className="relative mt-1">
                                                <span className="absolute left-3 top-2 text-slate-400">$</span>
                                                <input type="number" value={totalFee} onChange={e => setTotalFee(Number(e.target.value))} className="w-full pl-6 px-3 py-2 border rounded-lg outline-none focus:border-brand-900 font-mono" />
                                            </div>
                                        </div>
                                        <div>
                                            <label className="text-xs font-bold text-slate-400 uppercase">Tax Rate</label>
                                            <select value={clientTaxRate} onChange={e => setClientTaxRate(Number(e.target.value))} className="w-full mt-1 px-3 py-2 border rounded-lg bg-white outline-none focus:border-brand-900">
                                                <option value={0.325}>32.5%</option>
                                                <option value={0.345}>34.5% (Inc Med)</option>
                                                <option value={0.37}>37.0%</option>
                                                <option value={0.47}>47.0% (Inc Med)</option>
                                            </select>
                                        </div>
                                    </div>
                                    
                                    <div className="space-y-5">
                                        <div className="flex justify-between items-center pb-2 border-b border-slate-100">
                                            <span className="text-xs font-bold text-slate-400 uppercase">Apportionment</span>
                                            <span className={`text-xs font-bold px-2 py-0.5 rounded ${totalPortion === 100 ? 'bg-brand-50 text-brand-900' : 'bg-red-50 text-red-600'}`}>Total: {totalPortion}%</span>
                                        </div>
                                        {[
                                            { l: 'Investment', v: invPortion, s: setInvPortion },
                                            { l: 'Tax Advice', v: taxPortion, s: setTaxPortion },
                                            { l: 'Insurance', v: insPortion, s: setInsPortion },
                                            { l: 'Superannuation', v: superPortion, s: setSuperPortion }
                                        ].map((i, x) => (
                                            <div key={x} className="flex items-center gap-4">
                                                <span className="text-sm font-medium text-slate-700 w-32">{i.l}</span>
                                                <input type="range" min="0" max="100" value={i.v} onChange={e => i.s(Number(e.target.value))} className="flex-1 accent-brand-900" />
                                                <input type="number" value={i.v} onChange={e => i.s(Number(e.target.value))} className="w-16 text-right border-b border-slate-300 focus:border-brand-900 outline-none bg-transparent" />
                                                <span className="text-xs text-slate-400">%</span>
                                            </div>
                                        ))}
                                    </div>
                                </section>
                            </div>

                            {/* RIGHT PANEL */}
                            <div className="lg:col-span-5 space-y-6">
                                <div className="bg-brand-900 text-white p-8 rounded-2xl shadow-lg relative overflow-hidden">
                                    <div className="absolute top-0 right-0 w-48 h-48 bg-white opacity-5 rounded-full -mr-16 -mt-16"></div>
                                    <p className="text-brand-100 text-xs font-bold uppercase tracking-wider mb-2">Net Cost to Client</p>
                                    <div className="text-5xl font-bold tracking-tighter mb-1">${results.netCost.toLocaleString(undefined, {maximumFractionDigits:0})}</div>
                                    
                                    <div className="mt-8 pt-6 border-t border-brand-800 space-y-2 text-sm">
                                        <div className="flex justify-between opacity-80"><span>Total Fee</span><span>${totalFee.toLocaleString()}</span></div>
                                        <div className="flex justify-between opacity-80"><span>Deductible Amount</span><span>${results.deductible.toLocaleString(undefined, {maximumFractionDigits:0})}</span></div>
                                        <div className="flex justify-between text-brand-100 font-bold pt-2 text-lg"><span>Tax Refund</span><span>-${results.taxSaving.toLocaleString(undefined, {maximumFractionDigits:0})}</span></div>
                                    </div>
                                </div>

                                <div className="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                                    <h3 className="text-xs font-bold text-slate-400 uppercase tracking-wider mb-4">Legislative Links</h3>
                                    <div className="space-y-3">
                                        <a href="https://www.ato.gov.au/law/view/document?docid=TXD/TD20247/NAT/ATO/00001" target="_blank" className="flex items-center gap-3 p-3 rounded hover:bg-slate-50 transition group">
                                            <div className="bg-brand-50 text-brand-900 p-2 rounded"><Icon path={paths.link} /></div>
                                            <div>
                                                <span className="block text-sm font-bold text-slate-700 group-hover:text-brand-900">ATO TD 2024/7</span>
                                                <span className="block text-xs text-slate-500">Official Determination</span>
                                            </div>
                                        </a>
                                        <a href="http://www5.austlii.edu.au/au/legis/cth/consol_act/itaa1997240/s8.1.html" target="_blank" className="flex items-center gap-3 p-3 rounded hover:bg-slate-50 transition group">
                                            <div className="bg-slate-100 text-slate-600 p-2 rounded"><Icon path={paths.link} /></div>
                                            <div>
                                                <span className="block text-sm font-bold text-slate-700 group-hover:text-brand-900">s8-1 ITAA 1997</span>
                                                <span className="block text-xs text-slate-500">General Deductions</span>
                                            </div>
                                        </a>
                                        <a href="http://www5.austlii.edu.au/au/legis/cth/consol_act/itaa1997240/s25.5.html" target="_blank" className="flex items-center gap-3 p-3 rounded hover:bg-slate-50 transition group">
                                            <div className="bg-slate-100 text-slate-600 p-2 rounded"><Icon path={paths.link} /></div>
                                            <div>
                                                <span className="block text-sm font-bold text-slate-700 group-hover:text-brand-900">s25-5 ITAA 1997</span>
                                                <span className="block text-xs text-slate-500">Tax Affairs (QTRP)</span>
                                            </div>
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    ) : (
                        <div className="w-full max-w-2xl mx-auto py-12 text-center bg-white rounded-xl border border-slate-200 shadow-sm animate-fade-in">
                            <div className="mb-6"><div className="w-16 h-16 bg-brand-50 text-brand-900 rounded-full flex items-center justify-center mx-auto"><Icon path={paths.doc} className="w-8 h-8"/></div></div>
                            <h2 className="text-2xl font-bold text-slate-900 mb-2">Compliance Documents</h2>
                            <p className="text-slate-500 mb-8 max-w-md mx-auto">Generate records for your client and compliance file using the data currently entered in the calculator.</p>
                            
                            <div className="flex gap-4 justify-center">
                                <button onClick={() => download(`Invoice_${clientName}.txt`, generateInvoice())} className="flex items-center gap-2 px-6 py-3 border-2 border-slate-200 rounded-xl hover:border-brand-900 hover:text-brand-900 font-bold transition">
                                    Client Invoice
                                </button>
                                <button onClick={() => download(`FileNote_${clientName}.txt`, generateFileNote())} className="flex items-center gap-2 px-6 py-3 bg-brand-900 text-white rounded-xl hover:bg-brand-800 font-bold transition shadow-lg shadow-brand-900/20">
                                    Compliance File Note
                                </button>
                            </div>
                        </div>
                    )}
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<Page />);
    </script>
</body>
</html>
