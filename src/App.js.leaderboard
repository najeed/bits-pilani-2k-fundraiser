import React, { useState, useMemo } from 'react';
import { Award, BarChart2, Briefcase, Building, ChevronDown, ChevronUp, Globe, Gift, IndianRupee, Megaphone, Star, Target, ThumbsUp, Users, X } from 'lucide-react';

// --- MOCK DATA ---
const initialAmbassadors = [
    { id: 1, name: 'Anjali Mehta' },
    { id: 2, name: 'Rajesh Kumar' },
    { id: 3, name: 'Priya Sharma' },
];

const initialDonations = [
    { id: 1, name: 'Ravi Sharma', bitsId: '2000A7PS007P', amount: 250000, bhawan: 'Ram', discipline: 'CS', location: 'USA', referrerId: 1, message: 'Go BITS!', anonymous: false },
    { id: 2, name: 'Priya Singh', bitsId: '2000B3A3123P', amount: 200000, bhawan: 'Gandhi', discipline: 'EEE', location: 'India', referrerId: 2, message: 'Proud to contribute.', anonymous: false },
    { id: 3, name: 'Amit Patel', bitsId: '2000A1PS234P', amount: 150000, bhawan: 'Shankar', discipline: 'Mech', location: 'India', referrerId: 1, message: '', anonymous: true },
    { id: 4, name: 'Sunita Reddy', bitsId: '2000A4PS456P', amount: 175000, bhawan: 'Vyas', discipline: 'Chem', location: 'USA', referrerId: 3, message: 'For the future leaders!', anonymous: false },
    { id: 5, name: 'Vikram Kumar', bitsId: '2000A7PS010P', amount: 225000, bhawan: 'Ram', discipline: 'CS', location: 'UK', referrerId: 2, message: 'Great initiative!', anonymous: false },
    { id: 6, name: 'Sneha Desai', bitsId: '2000B2A890P', amount: 300000, bhawan: 'Meera', discipline: 'EEE', location: 'Singapore', referrerId: 1, message: '', anonymous: false },
];

const campaignGoal = 100000000; // 10 Crore

const milestones = [
    { threshold: 10000000, reward: 'Unlock: Batch Photo - Oasis \'00', unlocked: false },
    { threshold: 25000000, reward: 'Unlock: Reunion Perk - Priority Bar Access', unlocked: false },
    { threshold: 50000000, reward: 'Unlock: Video - APOGEE \'01 Highlights', unlocked: false },
    { threshold: 75000000, reward: 'Unlock: Batch Secret - The Library Incident', unlocked: false },
    { threshold: 100000000, reward: 'GOAL REACHED! Special Reunion Surprise!', unlocked: false },
];

// --- HELPER COMPONENTS ---
const Card = ({ children, className = '' }) => <div className={`bg-gray-800/50 rounded-xl border border-gray-700/50 shadow-lg p-6 backdrop-blur-sm ${className}`}>{children}</div>;
const StatCard = ({ icon, title, value, color }) => (
    <div className="bg-gray-800/60 p-4 rounded-lg flex items-center">
        <div className={`p-3 rounded-lg mr-4 ${color}`}>{icon}</div>
        <div>
            <p className="text-sm text-gray-400">{title}</p>
            <p className="text-2xl font-bold text-white">{value}</p>
        </div>
    </div>
);

// --- MAIN APP COMPONENT ---
export default function App() {
    const [donations, setDonations] = useState(initialDonations);
    const [ambassadors, setAmbassadors] = useState(initialAmbassadors);
    const [showModal, setShowModal] = useState(false);

    const totalRaised = useMemo(() => donations.reduce((sum, d) => sum + d.amount, 0), [donations]);
    const totalDonors = useMemo(() => donations.length, [donations]);
    const progress = useMemo(() => (totalRaised / campaignGoal) * 100, [totalRaised]);

    const ambassadorStats = useMemo(() => {
        return ambassadors.map(ambassador => {
            const influencedDonations = donations.filter(d => d.referrerId === ambassador.id);
            const influencedAmount = influencedDonations.reduce((sum, d) => sum + d.amount, 0);
            const influencedCount = influencedDonations.length;
            const influencedDisciplines = [...new Set(influencedDonations.map(d => d.discipline))].length;
            const influencedCountries = [...new Set(influencedDonations.map(d => d.location))].length;
            return { ...ambassador, influencedAmount, influencedCount, influencedDisciplines, influencedCountries };
        });
    }, [donations, ambassadors]);

    const topInfluencers = useMemo(() => [...ambassadorStats].sort((a, b) => b.influencedCount - a.influencedCount).slice(0, 3), [ambassadorStats]);
    const disciplineChampions = useMemo(() => [...ambassadorStats].sort((a, b) => b.influencedDisciplines - a.influencedDisciplines).slice(0, 3), [ambassadorStats]);
    const globalConnectors = useMemo(() => [...ambassadorStats].sort((a, b) => b.influencedCountries - a.influencedCountries).slice(0, 3), [ambassadorStats]);

    const bhawanBattle = useMemo(() => {
        const bhawans = donations.reduce((acc, d) => {
            acc[d.bhawan] = (acc[d.bhawan] || 0) + d.amount;
            return acc;
        }, {});
        return Object.entries(bhawans).sort((a, b) => b[1] - a[1]);
    }, [donations]);

    const DonationForm = () => {
        const [formData, setFormData] = useState({ name: '', bitsId: '', amount: '', bhawan: 'Ram', discipline: 'CS', referrerId: '1', location: 'India', anonymous: false, message: '', optIn: false });

        const handleSubmit = (e) => {
            e.preventDefault();
            const newDonation = { id: donations.length + 1, ...formData, amount: parseInt(formData.amount), referrerId: parseInt(formData.referrerId) };
            setDonations(prev => [newDonation, ...prev]);
            if (formData.optIn && !ambassadors.find(a => a.name === formData.name)) {
                setAmbassadors(prev => [...prev, { id: ambassadors.length + 1, name: formData.name }]);
            }
            setShowModal(false);
        };

        return (
            <div className="fixed inset-0 bg-black/70 flex items-center justify-center p-4 z-50">
                <Card className="w-full max-w-2xl relative">
                    <button onClick={() => setShowModal(false)} className="absolute top-4 right-4 text-gray-400 hover:text-white"><X /></button>
                    <h2 className="text-2xl font-bold text-white mb-4">Make Your Contribution</h2>
                    <form onSubmit={handleSubmit} className="space-y-4 max-h-[70vh] overflow-y-auto pr-2">
                        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div><label className="text-sm font-semibold text-gray-400">Full Name</label><input type="text" onChange={e => setFormData({...formData, name: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg focus:ring-2 focus:ring-indigo-500" required /></div>
                            <div><label className="text-sm font-semibold text-gray-400">BITS ID</label><input type="text" onChange={e => setFormData({...formData, bitsId: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg focus:ring-2 focus:ring-indigo-500" required /></div>
                        </div>
                        <div><label className="text-sm font-semibold text-gray-400">Amount (INR)</label><input type="number" onChange={e => setFormData({...formData, amount: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg focus:ring-2 focus:ring-indigo-500" required /></div>
                        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div><label className="text-sm font-semibold text-gray-400">Bhawan</label><select onChange={e => setFormData({...formData, bhawan: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg"><option>Ram</option><option>Gandhi</option><option>Shankar</option><option>Vyas</option><option>Meera</option></select></div>
                            <div><label className="text-sm font-semibold text-gray-400">Discipline</label><select onChange={e => setFormData({...formData, discipline: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg"><option>CS</option><option>EEE</option><option>Mech</option><option>Chem</option></select></div>
                        </div>
                        <div><label className="text-sm font-semibold text-gray-400">Ambassador / Referrer</label><select onChange={e => setFormData({...formData, referrerId: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg">{ambassadors.map(a => <option key={a.id} value={a.id}>{a.name}</option>)}</select></div>
                        <div><label className="text-sm font-semibold text-gray-400">Message to Batch</label><textarea onChange={e => setFormData({...formData, message: e.target.value})} className="mt-1 w-full p-2 bg-gray-700/50 border border-gray-600/80 rounded-lg" rows="2"></textarea></div>
                        <div className="flex items-center justify-between">
                            <div className="flex items-center"><input id="anon" type="checkbox" onChange={e => setFormData({...formData, anonymous: e.target.checked})} className="h-4 w-4 rounded bg-gray-700 border-gray-600 text-indigo-600" /><label htmlFor="anon" className="ml-2 text-sm text-gray-300">Donate Anonymously</label></div>
                            <div className="flex items-center"><input id="optin" type="checkbox" onChange={e => setFormData({...formData, optIn: e.target.checked})} className="h-4 w-4 rounded bg-gray-700 border-gray-600 text-indigo-600" /><label htmlFor="optin" className="ml-2 text-sm text-gray-300">Join as an Ambassador!</label></div>
                        </div>
                        <button type="submit" className="w-full mt-4 p-3 bg-indigo-600 text-white font-bold rounded-lg hover:bg-indigo-700 transition-colors">Submit Donation</button>
                    </form>
                </Card>
            </div>
        );
    };

    return (
        <div className="bg-gray-900 min-h-screen font-['Inter',_sans-serif] text-gray-300 p-4 sm:p-6 md:p-8">
            <style>{`@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap'); body { background-color: #111827; }`}</style>
            
            {showModal && <DonationForm />}

            <div className="max-w-7xl mx-auto">
                <header className="text-center mb-8">
                    <img src="https://upload.wikimedia.org/wikipedia/en/thumb/d/d3/BITS_Pilani-Logo.svg/1200px-BITS_Pilani-Logo.svg.png" alt="BITS Pilani Logo" className="w-20 h-20 mx-auto mb-4 bg-gray-200 p-2 rounded-full" />
                    <h1 className="text-4xl md:text-5xl font-extrabold text-white">The Millennium Legacy Catalyst</h1>
                    <p className="text-lg text-gray-400 mt-2">Batch of 2000 - Silver Jubilee Fund</p>
                </header>

                {/* --- Top Stats & Progress --- */}
                <Card className="mb-8">
                    <div className="grid grid-cols-1 md:grid-cols-3 gap-6 items-center">
                        <StatCard icon={<IndianRupee size={24} />} title="Total Raised" value={`₹${(totalRaised / 100000).toLocaleString('en-IN')} L`} color="bg-green-500/20 text-green-300" />
                        <StatCard icon={<Users size={24} />} title="Total Donors" value={totalDonors} color="bg-sky-500/20 text-sky-300" />
                        <StatCard icon={<Megaphone size={24} />} title="Ambassadors" value={ambassadors.length} color="bg-amber-500/20 text-amber-300" />
                    </div>
                    <div className="mt-6">
                        <div className="flex justify-between items-center mb-1 text-white">
                            <span className="font-bold">Campaign Progress</span>
                            <span className="font-bold">{progress.toFixed(2)}%</span>
                        </div>
                        <div className="w-full bg-gray-700/50 rounded-full h-4 border border-gray-600/50"><div className="bg-indigo-500 h-full rounded-full" style={{ width: `${progress}%` }}></div></div>
                    </div>
                     <button onClick={() => setShowModal(true)} className="w-full mt-6 p-3 bg-indigo-600 text-white font-bold rounded-lg hover:bg-indigo-700 transition-colors text-lg">Donate Now & Join the Movement</button>
                </Card>

                {/* --- Main Dashboard Grid --- */}
                <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    {/* --- Left Column: Ambassador Central --- */}
                    <div className="lg:col-span-2 space-y-8">
                        <Card>
                            <h2 className="text-2xl font-bold text-white mb-4">Ambassador Central</h2>
                            <div className="bg-gray-900/50 p-4 rounded-lg">
                                <h3 className="text-lg font-semibold text-amber-400 mb-2">🌟 Weekly Spotlight 🌟</h3>
                                <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                                    {topInfluencers.map((amb, i) => (
                                        <div key={amb.id} className="text-center p-3 bg-gray-800/70 rounded-lg">
                                            <p className="font-bold text-white">{i+1}. {amb.name}</p>
                                            <p className="text-sm text-gray-400">{amb.influencedCount} Donors | ₹{(amb.influencedAmount/100000).toFixed(1)}L</p>
                                        </div>
                                    ))}
                                </div>
                            </div>
                            <div className="mt-6">
                                <h3 className="text-lg font-semibold text-white mb-2">Leaderboards</h3>
                                <div className="space-y-4">
                                    <div>
                                        <p className="font-semibold text-indigo-300 flex items-center"><ThumbsUp size={16} className="mr-2"/>Top Influencers (by Donors)</p>
                                        <ol className="list-decimal list-inside text-gray-300 mt-1">
                                            {topInfluencers.map(a => <li key={a.id}>{a.name} ({a.influencedCount} donors)</li>)}
                                        </ol>
                                    </div>
                                    <div>
                                        <p className="font-semibold text-indigo-300 flex items-center"><Briefcase size={16} className="mr-2"/>Discipline Champions (by Reach)</p>
                                        <ol className="list-decimal list-inside text-gray-300 mt-1">
                                            {disciplineChampions.map(a => <li key={a.id}>{a.name} ({a.influencedDisciplines} disciplines)</li>)}
                                        </ol>
                                    </div>
                                    <div>
                                        <p className="font-semibold text-indigo-300 flex items-center"><Globe size={16} className="mr-2"/>Global Connectors (by Countries)</p>
                                        <ol className="list-decimal list-inside text-gray-300 mt-1">
                                            {globalConnectors.map(a => <li key={a.id}>{a.name} ({a.influencedCountries} countries)</li>)}
                                        </ol>
                                    </div>
                                </div>
                            </div>
                        </Card>
                        <Card>
                            <h2 className="text-2xl font-bold text-white mb-4">Live Challenges</h2>
                            <div className="space-y-6">
                                <div>
                                    <h3 className="text-lg font-bold text-rose-400 mb-2">Bhawan Battle</h3>
                                    <div className="space-y-2">
                                        {bhawanBattle.map(([bhawan, amount]) => (
                                            <div key={bhawan}>
                                                <p className="text-sm font-semibold text-white">{bhawan} - ₹{(amount/100000).toFixed(1)}L</p>
                                                <div className="w-full bg-gray-700/50 rounded-full h-2.5"><div className="bg-rose-500 h-full rounded-full" style={{width: `${(amount / bhawanBattle[0][1]) * 100}%`}}></div></div>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            </div>
                        </Card>
                    </div>

                    {/* --- Right Column: Recognition & Unlocks --- */}
                    <div className="space-y-8">
                        <Card>
                            <h2 className="text-2xl font-bold text-white mb-4">Milestone Unlocks</h2>
                            <div className="relative">
                                {/* Vertical line */}
                                <div className="absolute left-3 top-1 bottom-1 w-0.5 bg-gray-700"></div>
                                <ul className="space-y-6">
                                    {milestones.map((milestone, i) => (
                                        <li key={i} className="flex items-center">
                                            <div className={`z-10 w-6 h-6 rounded-full flex items-center justify-center ${totalRaised >= milestone.threshold ? 'bg-green-500' : 'bg-gray-600'}`}>
                                                {totalRaised >= milestone.threshold && <Star size={14} className="text-white"/>}
                                            </div>
                                            <div className="ml-4">
                                                <p className={`font-semibold ${totalRaised >= milestone.threshold ? 'text-white' : 'text-gray-500'}`}>{milestone.reward}</p>
                                                <p className={`text-sm ${totalRaised >= milestone.threshold ? 'text-green-400' : 'text-gray-600'}`}>Target: ₹{(milestone.threshold/10000000).toFixed(1)} Cr</p>
                                            </div>
                                        </li>
                                    ))}
                                </ul>
                            </div>
                        </Card>
                         <Card>
                            <h2 className="text-2xl font-bold text-white mb-4">Digital Donor Wall</h2>
                             <div className="max-h-60 overflow-y-auto pr-2 space-y-2">
                                 {donations.filter(d => !d.anonymous).map(d => (
                                     <div key={d.id} className="p-2 bg-gray-800/70 rounded-md text-sm">
                                         <p className="font-semibold text-white">{d.name}</p>
                                         {d.message && <p className="text-gray-400 italic">"{d.message}"</p>}
                                     </div>
                                 ))}
                             </div>
                        </Card>
                    </div>
                </div>
            </div>
        </div>
    );
}
