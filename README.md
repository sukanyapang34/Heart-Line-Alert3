<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Heart Line Alert - เตือนเร็ว ดูแลต่อเนื่อง ส่งต่อทัน</title>
    
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- React & Babel -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    
    <!-- Leaflet CSS & JS for Maps -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <style>
        body { font-family: 'Prompt', sans-serif; background-color: #f0f2f5; margin: 0; height: 100vh; overflow: hidden; }
        .phone-mockup {
            width: 340px; height: 700px; border: 12px solid #1f2937; border-radius: 40px;
            overflow: hidden; position: relative; background: #fff;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
        }
        .line-bg { background-color: #8bacd9; }
        .chat-bubble-user { background-color: #00B900; color: white; border-radius: 18px 18px 0 18px; }
        .chat-bubble-bot { background-color: #ffffff; color: #333; border-radius: 18px 18px 18px 0; }
        .hide-scroll::-webkit-scrollbar { display: none; }
        .hide-scroll { -ms-overflow-style: none; scrollbar-width: none; }
        #map { height: 100%; width: 100%; min-height: 250px; border-radius: 0.5rem; z-index: 1; }
        
        /* Dashboard Scrollbar */
        .dash-scroll::-webkit-scrollbar { width: 6px; }
        .dash-scroll::-webkit-scrollbar-track { background: #f1f1f1; }
        .dash-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;

        const initialPatients = [
            { id: 1, name: "สมชาย ใจดี", age: 65, gender: "ชาย", phone: "081-111-1111", diseases: ["HT", "DLP"], cvdRisk: "orange", lastBP: "145/90", lastSugar: "120", vhvName: "อสม. มาลี", nextAppt: "2026-07-15", lat: 13.7563, lng: 100.5018 },
            { id: 2, name: "สมศรี รักษา", age: 70, gender: "หญิง", phone: "082-222-2222", diseases: ["DM", "HT", "CKD"], cvdRisk: "red", lastBP: "160/100", lastSugar: "180", vhvName: "อสม. สมบัติ", nextAppt: "2026-07-10", lat: 13.7650, lng: 100.5200 },
            { id: 3, name: "วิชัย ใจเย็น", age: 55, gender: "ชาย", phone: "083-333-3333", diseases: ["DM"], cvdRisk: "yellow", lastBP: "130/80", lastSugar: "140", vhvName: "อสม. สมบัติ", nextAppt: "2026-08-01", lat: 13.7400, lng: 100.4900 },
            { id: 4, name: "มานี สุขใจ", age: 60, gender: "หญิง", phone: "084-444-4444", diseases: [], cvdRisk: "green", lastBP: "120/80", lastSugar: "95", vhvName: "อสม. มาลี", nextAppt: "2027-01-10", lat: 13.7500, lng: 100.5100 },
        ];

        const riskInfo = {
            green: { 
                color: "bg-green-500", pin: "green", label: "ระดับเขียว (ปกติ/ควบคุมได้)", 
                desc: "รักษาสุขภาพที่ดีไว้ ทานอาหาร 5 หมู่ ออกกำลังกาย 150 นาที/สัปดาห์ ติดตามปีละ 1 ครั้ง" 
            },
            yellow: { 
                color: "bg-yellow-400", pin: "orange", label: "ระดับเหลือง (ความเสี่ยงปานกลาง)", 
                desc: "เป้าหมาย: ชะลอไม่ให้ความเสี่ยงเพิ่มขึ้น เลี่ยงขยับไปสีส้ม อาหาร: ลดเครื่องปรุง/ของทอด ออกกำลังกายสม่ำเสมอ พักผ่อนให้พอ" 
            },
            orange: { 
                color: "bg-orange-500", pin: "orange", label: "ระดับส้ม (ความเสี่ยงสูง)", 
                desc: "เป้าหมาย: ลดความเสี่ยง/ป้องกันโรคแทรกซ้อน อาหาร: งดเค็มจัด เปลี่ยนเป็นต้ม/นึ่ง ทานยาสม่ำเสมอ งดเหล้าบุหรี่ พบแพทย์ทุก 3-6 เดือน" 
            },
            red: { 
                color: "bg-red-600", pin: "red", label: "ระดับแดง (ความเสี่ยงสูงมาก)", 
                desc: "เป้าหมาย: ป้องกันหัวใจวาย/เส้นเลือดสมอง ยา: ทานตามสั่งเคร่งครัด อาหาร: จืดสนิท สังเกตอาการเตือน เจ็บหน้าอก/ปากเบี้ยว รีบไป รพ. (1669)" 
            }
        };

        const PatientMap = ({ patients }) => {
            const mapRef = useRef(null);
            const mapInstance = useRef(null);

            useEffect(() => {
                if (!mapInstance.current && mapRef.current) {
                    // Initialize map centered at Bangkok
                    mapInstance.current = L.map(mapRef.current).setView([13.7563, 100.5018], 12);
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: '© OpenStreetMap contributors'
                    }).addTo(mapInstance.current);
                }

                if (mapInstance.current) {
                    // Clear existing markers
                    mapInstance.current.eachLayer((layer) => {
                        if (layer instanceof L.Marker) {
                            mapInstance.current.removeLayer(layer);
                        }
                    });

                    // Add markers for patients
                    patients.forEach(p => {
                        if (p.lat && p.lng) {
                            let markerColor = 'green';
                            if(p.cvdRisk === 'red') markerColor = 'red';
                            if(p.cvdRisk === 'orange') markerColor = 'darkorange';
                            if(p.cvdRisk === 'yellow') markerColor = '#eab308'; // yellow-500
                            
                            // Custom marker icon based on risk
                            const icon = L.divIcon({
                                className: 'custom-div-icon',
                                html: `<div style="background-color: ${markerColor}; width: 16px; height: 16px; border-radius: 50%; border: 2px solid white; box-shadow: 0 0 4px rgba(0,0,0,0.5);"></div>`,
                                iconSize: [16, 16],
                                iconAnchor: [8, 8]
                            });

                            L.marker([p.lat, p.lng], { icon }).addTo(mapInstance.current)
                                .bindPopup(`<div style="font-family:Prompt"><b>${p.name}</b><br/>ความเสี่ยง: ${riskInfo[p.cvdRisk].label}<br/>พิกัด: ${p.lat}, ${p.lng}<br/>อสม.รับผิดชอบ: ${p.vhvName}</div>`);
                        }
                    });

                    // Force map update after render
                    setTimeout(() => mapInstance.current.invalidateSize(), 100);
                }
            }, [patients]);

            return <div id="map" ref={mapRef} className="shadow-sm border border-gray-200"></div>;
        };

        const LineSimulator = ({ addAlert, patients }) => {
            const [chat, setChat] = useState([
                { sender: 'bot', text: 'สวัสดีค่ะ ขอต้อนรับสู่ระบบ Heart Line Alert ❤️\nระบบพร้อมดูแลคุณแล้วค่ะ', time: '08:00' }
            ]);
            const chatEndRef = useRef(null);

            useEffect(() => {
                chatEndRef.current?.scrollIntoView({ behavior: "smooth" });
            }, [chat]);

            const addMessage = (sender, text) => {
                const time = new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' });
                setChat(prev => [...prev, { sender, text, time }]);
            };

            // ระบบเตือนยา
            const triggerMedReminder = () => {
                addMessage('bot', '💊 สวัสดีค่ะ วันนี้ถึงเวลารับประทานยาแล้วนะคะ\nกรุณากดตอบกลับ:\n\n1 = กินยาแล้ว\n2 = ยังไม่ได้กิน\n3 = ยาหมด/มีปัญหาเรื่องยา');
            };

            // ระบบเตือนนัด
            const triggerApptReminder = () => {
                addMessage('bot', '🏥 แจ้งเตือนนัดตรวจสุขภาพ\nคุณมีนัดที่ รพ.สต./คลินิก NCD\nวันที่ 15 ก.ค. 2026 เวลา 08:30 น.\nกรุณานำสมุดประจำตัว ยาเดิม และผลวัดความดัน/น้ำตาลมาด้วยค่ะ\n\nกด 1 = ไปตามนัด\nกด 2 = ขอเลื่อนนัด\nกด 3 = ไม่มีคนพาไป');
            };

            const handleReply = (msg) => {
                addMessage('user', msg);
                const lastBotMsg = [...chat].reverse().find(m => m.sender === 'bot')?.text || "";
                const isMed = lastBotMsg.includes('รับประทานยา');
                const isAppt = lastBotMsg.includes('นัดตรวจสุขภาพ');

                setTimeout(() => {
                    if (isMed) {
                        if (msg === '1') {
                            addMessage('bot', 'ยอดเยี่ยมมากค่ะ ทานยาสม่ำเสมอช่วยให้สุขภาพแข็งแรงนะคะ 💚 (บันทึก adherence ดี)');
                        } else if (msg === '2') {
                            addMessage('bot', 'อย่าลืมทานยานะคะ ระบบจะเตือนซ้ำอีกครั้งใน 30 นาทีค่ะ ⏱️\n(หากไม่ตอบ 2 ครั้ง อสม. จะโทรติดตาม)');
                            addAlert({ type: 'yellow', patient: 'สมชาย ใจดี', message: 'ยังไม่ได้ทานยา (ระบบกำลังนับถอยหลังเตือนซ้ำ)' });
                        } else if (msg === '3') {
                            addMessage('bot', 'ระบบได้แจ้งพยาบาลเพื่อตรวจสอบเรื่องยาให้คุณแล้วค่ะ 🩺');
                            addAlert({ type: 'yellow', patient: 'สมชาย ใจดี', message: 'ยาหมด/มีปัญหาเรื่องยา (ระดับเหลือง: แจ้งพยาบาลตรวจสอบ)' });
                        } else {
                             addMessage('bot', 'กรุณากด 1, 2 หรือ 3 เพื่อตอบกลับค่ะ');
                        }
                    } else if (isAppt) {
                        if (msg === '1') {
                            addMessage('bot', 'รับทราบค่ะ เดินทางปลอดภัยนะคะ อย่าลืมนำสมุดประจำตัวมาด้วยค่ะ 🚙');
                        } else if (msg === '2') {
                            addMessage('bot', 'รับทราบค่ะ พยาบาลจะติดต่อกลับเพื่อจัดวันนัดใหม่ให้นะคะ 📅');
                            addAlert({ type: 'yellow', patient: 'สมชาย ใจดี', message: 'ขอเลื่อนนัด (รอพยาบาลติดต่อจัดวันนัดใหม่)' });
                        } else if (msg === '3') {
                            addMessage('bot', 'ระบบได้แจ้ง อสม. และญาติ เพื่อช่วยประสานงานเรื่องการเดินทางให้แล้วค่ะ 🤝');
                            addAlert({ type: 'yellow', patient: 'สมชาย ใจดี', message: 'ไม่มีคนพาไปตามนัด (อสม./ญาติช่วยประสาน)' });
                        } else {
                             addMessage('bot', 'กรุณากด 1, 2 หรือ 3 เพื่อตอบกลับค่ะ');
                        }
                    } else {
                        addMessage('bot', 'ระบบบันทึกข้อมูลเรียบร้อยค่ะ หากมีอาการผิดปกติสามารถกดปุ่ม "ประเมิน" ได้ตลอดเวลาค่ะ');
                    }
                }, 1000);
            };

            const [showAssessment, setShowAssessment] = useState(false);
            const [assessData, setAssessData] = useState({
                chestPain: false, radiatingPain: false, shortnessBreath: false, sweating: false, missedMeds: false, bp: '', sugar: ''
            });

            const submitAssessment = () => {
                setShowAssessment(false);
                addMessage('user', 'ส่งแบบประเมินอาการประจำวันแล้ว');
                
                setTimeout(() => {
                    let riskLevel = 'green';
                    let alertMsg = '';
                    
                    // ระดับแดง: เสี่ยง ACS
                    if (assessData.chestPain && assessData.radiatingPain || assessData.sweating || assessData.shortnessBreath) {
                        riskLevel = 'red';
                        alertMsg = '🚨 พบอาการเสี่ยงหัวใจขาดเลือดเฉียบพลัน!\nกรุณาหยุดกิจกรรม ให้นั่งพัก ห้ามขับรถเอง\n\nให้ญาติโทร 1669 หรือนำส่งโรงพยาบาลทันที!\nระบบได้แจ้ง อสม. และพยาบาลแล้ว';
                        addAlert({ type: 'red', patient: 'สมชาย ใจดี', message: '🚨 อาการเสี่ยงหัวใจขาดเลือดเฉียบพลัน (ACS)! เจ็บร้าว/เหนื่อย/เหงื่อแตก ระบบแจ้งญาติและประสาน 1669 ทันที' });
                    } 
                    // ระดับเหลือง: ต้องเฝ้าระวัง
                    else if (assessData.chestPain || assessData.missedMeds || parseInt(assessData.sugar) > 180 || parseInt(assessData.bp?.split('/')[0] || 0) > 160) {
                        riskLevel = 'yellow';
                        alertMsg = '⚠️ อาการของคุณอยู่ในระดับเฝ้าระวัง\nระบบแจ้ง อสม. โทรติดตามภายใน 24 ชม. และพยาบาลจะประเมินซ้ำค่ะ หากจำเป็นจะนัดเข้าคลินิกเร็วขึ้น';
                        addAlert({ type: 'yellow', patient: 'สมชาย ใจดี', message: 'ระดับเหลือง: ลืมยา/ความดันสูงซ้ำ/เจ็บหน้าอกเล็กน้อย อสม.ต้องโทรติดตามภายใน 24 ชม.' });
                    } 
                    // ระดับเขียว: ปกติ
                    else {
                        alertMsg = '💚 อาการปกติ ควบคุมได้ดีมากค่ะ!\nอย่าลืมหลัก 3อ. 2ส. เพื่อสุขภาพที่ดีนะคะ ติดตามตามรอบปกติค่ะ';
                    }

                    addMessage('bot', alertMsg);
                }, 1500);
            };

            return (
                <div className="flex flex-col items-center h-full">
                    <h2 className="text-lg font-bold text-gray-700 mb-2">หน้าจอผู้ป่วย (จำลอง LINE)</h2>
                    <div className="phone-mockup flex flex-col shadow-xl">
                        {/* Status Bar */}
                        <div className="bg-gray-800 text-white text-[10px] px-4 py-1 flex justify-between">
                            <span>08:00</span>
                            <div className="flex space-x-1"><span>📶</span><span>🔋</span></div>
                        </div>
                        {/* LINE Header */}
                        <div className="bg-[#00B900] text-white px-4 py-3 flex items-center shadow-md z-10">
                            <div className="w-8 h-8 bg-white rounded-full flex items-center justify-center text-[#00B900] font-bold mr-3 text-xl">♥</div>
                            <span className="font-semibold flex-1">Heart Line Alert</span>
                            <span className="text-xl">≡</span>
                        </div>
                        
                        {/* Chat Area */}
                        <div className="flex-1 line-bg p-4 overflow-y-auto hide-scroll flex flex-col space-y-4 relative">
                            {chat.map((msg, i) => (
                                <div key={i} className={`flex ${msg.sender === 'user' ? 'justify-end' : 'justify-start'}`}>
                                    {msg.sender === 'bot' && <div className="w-8 h-8 rounded-full bg-white flex-shrink-0 mr-2 flex items-center justify-center text-sm shadow mt-1">♥</div>}
                                    <div className="flex flex-col max-w-[75%]">
                                        <div className={`px-3 py-2 text-sm shadow-sm whitespace-pre-wrap leading-relaxed ${msg.sender === 'user' ? 'chat-bubble-user' : 'chat-bubble-bot'}`}>
                                            {msg.text}
                                        </div>
                                        <span className={`text-[10px] text-gray-700 mt-0.5 ${msg.sender === 'user' ? 'text-right mr-1' : 'text-left ml-1'}`}>{msg.time}</span>
                                    </div>
                                </div>
                            ))}
                            <div ref={chatEndRef} />
                        </div>

                        {/* Assessment Modal inside Phone */}
                        {showAssessment && (
                            <div className="absolute inset-0 bg-black bg-opacity-60 flex justify-center items-end p-2 pb-20 z-20 animate-fade-in">
                                <div className="bg-white rounded-t-2xl w-full p-4 shadow-2xl max-h-[90%] overflow-y-auto hide-scroll">
                                    <h3 className="font-bold text-md mb-3 text-blue-800 border-b pb-2">ประเมินอาการประจำวัน</h3>
                                    
                                    <div className="space-y-2 mb-4">
                                        <label className="flex items-start space-x-2 p-2 bg-gray-50 rounded border border-gray-100">
                                            <input type="checkbox" className="mt-1" onChange={e=>setAssessData({...assessData, chestPain: e.target.checked})} />
                                            <span className="text-sm">วันนี้มีอาการเจ็บแน่นหน้าอกหรือไม่ (เกิน 20 นาทีหรือไม่?)</span>
                                        </label>
                                        {assessData.chestPain && (
                                            <label className="flex items-start space-x-2 ml-4 p-2 bg-red-50 rounded border border-red-100">
                                                <input type="checkbox" className="mt-1" onChange={e=>setAssessData({...assessData, radiatingPain: e.target.checked})} />
                                                <span className="text-sm text-red-700 font-medium">เจ็บร้าวไปแขนซ้าย กราม ไหล่ หรือหลังหรือไม่</span>
                                            </label>
                                        )}
                                        <label className="flex items-start space-x-2 p-2 bg-gray-50 rounded border border-gray-100">
                                            <input type="checkbox" className="mt-1" onChange={e=>setAssessData({...assessData, shortnessBreath: e.target.checked})} />
                                            <span className="text-sm">มีเหนื่อยง่าย หายใจไม่อิ่ม นอนราบไม่ได้หรือไม่</span>
                                        </label>
                                        <label className="flex items-start space-x-2 p-2 bg-gray-50 rounded border border-gray-100">
                                            <input type="checkbox" className="mt-1" onChange={e=>setAssessData({...assessData, sweating: e.target.checked})} />
                                            <span className="text-sm">มีเหงื่อแตก ใจสั่น หน้ามืด คลื่นไส้ อาเจียนหรือไม่</span>
                                        </label>
                                        <label className="flex items-start space-x-2 p-2 bg-gray-50 rounded border border-gray-100">
                                            <input type="checkbox" className="mt-1" onChange={e=>setAssessData({...assessData, missedMeds: e.target.checked})} />
                                            <span className="text-sm text-yellow-700">ลืมกินยาหรือหยุดยาเองหรือไม่</span>
                                        </label>
                                    </div>

                                    <div className="grid grid-cols-2 gap-3 mb-4">
                                        <div>
                                            <label className="text-xs text-gray-600 font-medium mb-1 block">วันนี้วัดความดันได้เท่าไร</label>
                                            <input type="text" placeholder="เช่น 130/80" className="w-full border border-gray-300 rounded p-1.5 text-sm focus:ring-1 focus:ring-blue-500" onChange={e=>setAssessData({...assessData, bp: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="text-xs text-gray-600 font-medium mb-1 block">วันนี้วัดน้ำตาลได้เท่าไร</label>
                                            <input type="number" placeholder="เช่น 110" className="w-full border border-gray-300 rounded p-1.5 text-sm focus:ring-1 focus:ring-blue-500" onChange={e=>setAssessData({...assessData, sugar: e.target.value})} />
                                        </div>
                                    </div>

                                    <div className="flex space-x-2 mt-2">
                                        <button onClick={() => setShowAssessment(false)} className="flex-1 py-2 bg-gray-200 text-gray-700 rounded-lg text-sm font-semibold">ยกเลิก</button>
                                        <button onClick={submitAssessment} className="flex-1 py-2 bg-[#00B900] text-white rounded-lg text-sm font-semibold shadow-md">บันทึกส่งข้อมูล</button>
                                    </div>
                                </div>
                            </div>
                        )}

                        {/* LINE Input Area & Menu */}
                        <div className="bg-white p-2 border-t flex flex-col z-10">
                            <div className="flex space-x-2 mb-2">
                                <button onClick={() => handleReply('1')} className="flex-1 bg-gray-100 border border-gray-200 rounded-full py-1.5 text-xs text-gray-700 font-medium hover:bg-gray-200">พิมพ์ 1</button>
                                <button onClick={() => handleReply('2')} className="flex-1 bg-gray-100 border border-gray-200 rounded-full py-1.5 text-xs text-gray-700 font-medium hover:bg-gray-200">พิมพ์ 2</button>
                                <button onClick={() => handleReply('3')} className="flex-1 bg-gray-100 border border-gray-200 rounded-full py-1.5 text-xs text-gray-700 font-medium hover:bg-gray-200">พิมพ์ 3</button>
                            </div>
                            <div className="grid grid-cols-3 gap-2">
                                <button onClick={triggerMedReminder} className="bg-blue-50 text-blue-700 py-2 rounded-lg text-xs font-semibold flex flex-col items-center border border-blue-100">
                                    <span className="text-xl mb-1">💊</span> จำลองเตือนยา
                                </button>
                                <button onClick={triggerApptReminder} className="bg-purple-50 text-purple-700 py-2 rounded-lg text-xs font-semibold flex flex-col items-center border border-purple-100">
                                    <span className="text-xl mb-1">📅</span> จำลองเตือนนัด
                                </button>
                                <button onClick={() => setShowAssessment(true)} className="bg-red-50 text-red-700 py-2 rounded-lg text-xs font-semibold flex flex-col items-center border border-red-100">
                                    <span className="text-xl mb-1">❤️</span> ประเมินอาการ
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            );
        };

        const RegistrationModal = ({ onClose, onSave }) => {
            const [formData, setFormData] = useState({
                name: '', age: '', gender: 'ชาย', phone: '', diseases: [], meds: '', 
                lastBP: '', lastSugar: '', cvdRisk: 'yellow', vhvName: '', relativePhone: '',
                lat: '13.8200', lng: '100.5500', nextAppt: ''
            });

            const handleDisease = (d) => {
                const updated = formData.diseases.includes(d) 
                    ? formData.diseases.filter(x => x !== d) 
                    : [...formData.diseases, d];
                setFormData({...formData, diseases: updated});
            };

            const handleSubmit = (e) => {
                e.preventDefault();
                onSave({
                    ...formData, 
                    id: Date.now(),
                    lat: parseFloat(formData.lat),
                    lng: parseFloat(formData.lng)
                });
                onClose();
            };

            return (
                <div className="fixed inset-0 bg-black bg-opacity-60 flex items-center justify-center p-4 z-50">
                    <div className="bg-white rounded-xl shadow-2xl w-full max-w-4xl max-h-[95vh] flex flex-col">
                        <div className="bg-blue-800 text-white px-6 py-4 rounded-t-xl flex justify-between items-center shrink-0">
                            <h2 className="text-xl font-bold">📝 ระบบลงทะเบียนผู้ป่วยใหม่ (บันทึกข้อมูลพื้นฐาน)</h2>
                            <button onClick={onClose} className="text-white hover:text-gray-200 text-3xl leading-none">&times;</button>
                        </div>
                        <div className="p-6 overflow-y-auto dash-scroll flex-1">
                            <form id="regForm" onSubmit={handleSubmit} className="space-y-6">
                                {/* Basic Info */}
                                <div>
                                    <h3 className="text-lg font-semibold text-gray-800 border-b pb-2 mb-3">1. ข้อมูลทั่วไป</h3>
                                    <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
                                        <div className="col-span-2">
                                            <label className="block text-sm font-medium text-gray-700 mb-1">ชื่อ-สกุล</label>
                                            <input type="text" required className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, name: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">อายุ</label>
                                            <input type="number" required className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, age: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">เพศ</label>
                                            <select className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, gender: e.target.value})}>
                                                <option>ชาย</option><option>หญิง</option>
                                            </select>
                                        </div>
                                        <div className="col-span-2">
                                            <label className="block text-sm font-medium text-gray-700 mb-1">เบอร์โทรศัพท์ (ผู้ป่วย)</label>
                                            <input type="tel" required className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, phone: e.target.value})} />
                                        </div>
                                        <div className="col-span-2">
                                            <label className="block text-sm font-medium text-gray-700 mb-1">เบอร์โทรญาติหรือผู้ดูแล</label>
                                            <input type="tel" className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, relativePhone: e.target.value})} />
                                        </div>
                                    </div>
                                </div>

                                {/* Clinical Data */}
                                <div className="bg-gray-50 p-4 rounded-lg border border-gray-200">
                                    <h3 className="text-lg font-semibold text-gray-800 border-b border-gray-300 pb-2 mb-3">2. ข้อมูลสุขภาพและการรักษา</h3>
                                    
                                    <label className="block text-sm font-medium text-gray-700 mb-2">โรคประจำตัว (เลือกได้มากกว่า 1)</label>
                                    <div className="flex flex-wrap gap-4 mb-4">
                                        {['DM', 'HT', 'DLP', 'CKD'].map(d => (
                                            <label key={d} className="flex items-center space-x-2 bg-white px-4 py-2 border rounded shadow-sm cursor-pointer hover:bg-gray-100">
                                                <input type="checkbox" className="rounded text-blue-600 w-4 h-4" onChange={() => handleDisease(d)} />
                                                <span className="font-semibold text-gray-800">{d}</span>
                                            </label>
                                        ))}
                                    </div>
                                    
                                    <div className="mb-4">
                                        <label className="block text-sm font-medium text-gray-700 mb-1">รายการยาที่ใช้ปัจจุบัน</label>
                                        <textarea className="w-full border border-gray-300 rounded-md p-2 text-sm" rows="2" placeholder="ระบุรายการยาที่ผู้ป่วยใช้..." onChange={e=>setFormData({...formData, meds: e.target.value})}></textarea>
                                    </div>

                                    <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">ค่าความดันโลหิตล่าสุด</label>
                                            <input type="text" placeholder="เช่น 120/80" className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, lastBP: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">ค่าน้ำตาลในเลือดล่าสุด</label>
                                            <input type="text" placeholder="mg/dL" className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, lastSugar: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">วันนัดครั้งถัดไป</label>
                                            <input type="date" className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, nextAppt: e.target.value})} />
                                        </div>
                                    </div>
                                </div>

                                {/* CVD Risk Table */}
                                <div>
                                    <h3 className="text-lg font-semibold text-gray-800 mb-2">3. ระดับ CVD Risk ตามตารางสี</h3>
                                    <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
                                        {Object.keys(riskInfo).map(key => (
                                            <label key={key} className={`border-2 rounded-xl p-3 flex items-start cursor-pointer transition-all ${formData.cvdRisk === key ? `border-[${riskInfo[key].color.replace('bg-','')}] bg-gray-50 shadow-md ring-2 ring-opacity-50 ring-${riskInfo[key].color.replace('bg-','')}` : 'border-gray-200 hover:bg-gray-50'}`}>
                                                <input type="radio" name="risk" className="mt-1.5 mr-3 h-5 w-5 cursor-pointer" checked={formData.cvdRisk === key} onChange={() => setFormData({...formData, cvdRisk: key})} />
                                                <div className="flex-1">
                                                    <div className="font-bold flex items-center mb-1 text-sm">
                                                        <span className={`w-4 h-4 rounded-full mr-2 shadow-sm ${riskInfo[key].color}`}></span>
                                                        {riskInfo[key].label}
                                                    </div>
                                                    <div className="text-[12px] text-gray-600 leading-relaxed pr-2">{riskInfo[key].desc}</div>
                                                </div>
                                            </label>
                                        ))}
                                    </div>
                                </div>

                                {/* GIS & Admin */}
                                <div className="bg-blue-50 p-4 rounded-lg border border-blue-200">
                                    <h3 className="text-lg font-semibold text-blue-900 border-b border-blue-200 pb-2 mb-3">4. ข้อมูลการติดตาม (GIS & อสม.)</h3>
                                    <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">ชื่อ อสม. ผู้รับผิดชอบ</label>
                                            <input type="text" required className="w-full border border-gray-300 rounded-md p-2" placeholder="เช่น อสม. สมศรี" onChange={e=>setFormData({...formData, vhvName: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">พิกัดบ้าน (Latitude)</label>
                                            <input type="text" defaultValue="13.8200" className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, lat: e.target.value})} />
                                        </div>
                                        <div>
                                            <label className="block text-sm font-medium text-gray-700 mb-1">พิกัดบ้าน (Longitude)</label>
                                            <input type="text" defaultValue="100.5500" className="w-full border border-gray-300 rounded-md p-2" onChange={e=>setFormData({...formData, lng: e.target.value})} />
                                        </div>
                                    </div>
                                </div>
                            </form>
                        </div>
                        <div className="p-4 border-t bg-gray-50 rounded-b-xl flex justify-end space-x-3 shrink-0">
                            <button type="button" onClick={onClose} className="px-6 py-2.5 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-100 font-semibold">ยกเลิก</button>
                            <button type="submit" form="regForm" className="px-6 py-2.5 bg-blue-700 text-white rounded-lg hover:bg-blue-800 font-bold shadow-lg">💾 บันทึกข้อมูลผู้ป่วย</button>
                        </div>
                    </div>
                </div>
            );
        };

        const Dashboard = ({ patients, onAddPatient, alerts, onClearAlert }) => {
            
            // Function to export to CSV (Google Sheets compatible)
            const exportToCSV = () => {
                const headers = ["ID", "ชื่อ-สกุล", "อายุ", "เพศ", "เบอร์โทรผู้ป่วย", "เบอร์โทรญาติ", "โรคประจำตัว", "ยาที่ใช้", "CVD Risk", "ความดันล่าสุด", "น้ำตาลล่าสุด", "อสม.ผู้รับผิดชอบ", "วันนัดครั้งถัดไป", "พิกัด Latitude", "พิกัด Longitude"];
                const rows = patients.map(p => [
                    p.id, p.name, p.age, p.gender, p.phone, p.relativePhone || '-', 
                    p.diseases.join('; '), p.meds || '-', p.cvdRisk, 
                    p.lastBP, p.lastSugar, p.vhvName, p.nextAppt, p.lat, p.lng
                ]);
                
                let csvContent = "data:text/csv;charset=utf-8,\uFEFF"; // Add BOM for Thai characters in Excel/Google Sheets
                csvContent += headers.join(",") + "\n";
                rows.forEach(rowArray => {
                    // Escape commas in fields
                    let row = rowArray.map(field => `"${String(field).replace(/"/g, '""')}"`).join(",");
                    csvContent += row + "\n";
                });

                const encodedUri = encodeURI(csvContent);
                const link = document.createElement("a");
                link.setAttribute("href", encodedUri);
                link.setAttribute("download", `HeartLineAlert_Data_${new Date().toISOString().split('T')[0]}.csv`);
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
            };

            return (
                <div className="flex-1 bg-white rounded-2xl shadow-lg border border-gray-200 p-5 flex flex-col h-full overflow-hidden">
                    {/* Header */}
                    <div className="flex flex-col lg:flex-row justify-between items-start lg:items-center mb-5 shrink-0 gap-4">
                        <div>
                            <h2 className="text-2xl font-bold text-blue-900">แดชบอร์ดติดตามผู้ป่วย Heart Line Alert</h2>
                            <p className="text-gray-500 text-sm mt-1">เตือนเร็ว ดูแลต่อเนื่อง ส่งต่อทัน (อัปเดตข้อมูล Real-time)</p>
                        </div>
                        <div className="flex space-x-3 w-full lg:w-auto">
                            <button onClick={exportToCSV} className="flex-1 lg:flex-none bg-green-600 text-white px-4 py-2 rounded-lg font-medium shadow hover:bg-green-700 transition flex items-center justify-center text-sm border-b-4 border-green-800 active:border-b-0 active:mt-1">
                                <svg className="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" /></svg>
                                ส่งออกข้อมูล (Google Sheets)
                            </button>
                            <button onClick={onAddPatient} className="flex-1 lg:flex-none bg-blue-600 text-white px-4 py-2 rounded-lg font-medium shadow hover:bg-blue-700 transition flex items-center justify-center text-sm border-b-4 border-blue-800 active:border-b-0 active:mt-1">
                                <span className="mr-1 text-lg leading-none">+</span> ลงทะเบียนผู้ป่วยใหม่
                            </button>
                        </div>
                    </div>

                    <div className="grid grid-cols-1 xl:grid-cols-3 gap-5 flex-1 min-h-0">
                        
                        {/* Left Col: Alerts & Map */}
                        <div className="flex flex-col space-y-5 h-full">
                            
                            {/* Alert Feed (Real-time) */}
                            <div className="bg-gray-50 p-4 rounded-xl border border-gray-200 flex flex-col shrink-0 max-h-[40%]">
                                <div className="text-red-700 text-sm font-bold mb-3 flex items-center border-b border-gray-200 pb-2">
                                    <span className="mr-2 text-xl animate-pulse">🔔</span> การแจ้งเตือนที่ต้องติดตาม (Real-time)
                                </div>
                                <div className="overflow-y-auto dash-scroll space-y-2 pr-2">
                                    {alerts.length === 0 ? (
                                        <div className="text-sm text-gray-500 italic text-center py-4 bg-white rounded border border-dashed">ไม่มีการแจ้งเตือนฉุกเฉินในขณะนี้</div>
                                    ) : alerts.map(alert => (
                                        <div key={alert.id} className={`p-3 text-sm rounded-lg shadow-md border-l-4 ${alert.type === 'red' ? 'bg-red-50 text-red-900 border-red-600' : 'bg-yellow-50 border-yellow-500 text-yellow-900'}`}>
                                            <div className="flex justify-between items-start mb-1">
                                                <span className="font-bold">{alert.patient}</span>
                                                <span className="text-[10px] bg-white px-1.5 py-0.5 rounded shadow-sm opacity-80">{alert.time}</span>
                                            </div>
                                            <p className="leading-tight mb-2 font-medium">{alert.message}</p>
                                            <button onClick={() => onClearAlert(alert.id)} className="text-[11px] bg-white border border-gray-300 px-2 py-1 rounded hover:bg-gray-100 text-gray-700 w-full text-center font-semibold transition">รับทราบ / จัดการแล้ว</button>
                                        </div>
                                    ))}
                                </div>
                            </div>

                            {/* GIS Map */}
                            <div className="bg-white rounded-xl border border-gray-200 overflow-hidden flex flex-col flex-1 min-h-[250px]">
                                <div className="bg-slate-800 px-4 py-2 border-b text-sm font-bold text-white flex justify-between items-center shrink-0">
                                    <span>📍 แผนที่พิกัดบ้านผู้ป่วย (GIS)</span>
                                </div>
                                <div className="bg-gray-100 px-2 py-1 flex justify-center space-x-3 text-[10px] font-medium border-b">
                                    <span className="flex items-center"><span className="w-2.5 h-2.5 rounded-full bg-red-600 mr-1 shadow-sm border border-white"></span> แดง (ACS)</span>
                                    <span className="flex items-center"><span className="w-2.5 h-2.5 rounded-full bg-orange-500 mr-1 shadow-sm border border-white"></span> ส้ม (สูง)</span>
                                    <span className="flex items-center"><span className="w-2.5 h-2.5 rounded-full bg-yellow-400 mr-1 shadow-sm border border-white"></span> เหลือง (เฝ้าระวัง)</span>
                                    <span className="flex items-center"><span className="w-2.5 h-2.5 rounded-full bg-green-500 mr-1 shadow-sm border border-white"></span> เขียว (ปกติ)</span>
                                </div>
                                <div className="flex-1 relative">
                                    <PatientMap patients={patients} />
                                </div>
                            </div>
                        </div>

                        {/* Right Col: Stats & Table */}
                        <div className="xl:col-span-2 flex flex-col space-y-5 h-full min-h-0">
                            {/* Stats */}
                            <div className="grid grid-cols-2 md:grid-cols-4 gap-3 shrink-0">
                                <div className="bg-gray-50 p-4 rounded-xl border border-gray-200 flex flex-col justify-center">
                                    <div className="text-gray-500 text-xs font-semibold uppercase mb-1">ผู้ป่วยลงทะเบียน</div>
                                    <div className="text-3xl font-bold text-gray-800 leading-none">{patients.length} <span className="text-sm font-normal text-gray-500">คน</span></div>
                                </div>
                                <div className="bg-red-50 p-4 rounded-xl border border-red-200 flex flex-col justify-center shadow-sm">
                                    <div className="text-red-700 text-xs font-semibold uppercase mb-1">ระดับแดง (ACS)</div>
                                    <div className="text-3xl font-bold text-red-600 leading-none">{patients.filter(p=>p.cvdRisk==='red').length} <span className="text-sm font-normal text-red-400">คน</span></div>
                                </div>
                                <div className="bg-orange-50 p-4 rounded-xl border border-orange-200 flex flex-col justify-center">
                                    <div className="text-orange-700 text-xs font-semibold uppercase mb-1">ระดับส้ม</div>
                                    <div className="text-3xl font-bold text-orange-600 leading-none">{patients.filter(p=>p.cvdRisk==='orange').length} <span className="text-sm font-normal text-orange-400">คน</span></div>
                                </div>
                                <div className="bg-yellow-50 p-4 rounded-xl border border-yellow-200 flex flex-col justify-center">
                                    <div className="text-yellow-700 text-xs font-semibold uppercase mb-1">ระดับเหลือง</div>
                                    <div className="text-3xl font-bold text-yellow-600 leading-none">{patients.filter(p=>p.cvdRisk==='yellow').length} <span className="text-sm font-normal text-yellow-400">คน</span></div>
                                </div>
                            </div>

                            {/* Patient Table */}
                            <div className="border border-gray-200 rounded-xl flex flex-col flex-1 min-h-0 overflow-hidden shadow-sm">
                                <div className="bg-blue-50 px-4 py-3 border-b border-blue-100 flex justify-between items-center shrink-0">
                                    <h3 className="font-semibold text-blue-900 text-sm">📋 ทะเบียนรายชื่อผู้ป่วยในความดูแล (คลิกดูรายละเอียด)</h3>
                                    <input type="text" placeholder="ค้นหาชื่อ, โรค, อสม..." className="border border-gray-300 rounded-md px-3 py-1.5 text-xs w-48 shadow-inner focus:ring-2 focus:ring-blue-400 outline-none" />
                                </div>
                                <div className="overflow-auto flex-1 dash-scroll">
                                    <table className="w-full text-left text-sm whitespace-nowrap">
                                        <thead className="bg-gray-100 text-gray-700 sticky top-0 z-10 text-xs shadow-sm">
                                            <tr>
                                                <th className="px-4 py-3">CVD Risk</th>
                                                <th className="px-4 py-3">ชื่อ-สกุล (อายุ)</th>
                                                <th className="px-4 py-3">โรคประจำตัว</th>
                                                <th className="px-4 py-3">ความดัน/น้ำตาล</th>
                                                <th className="px-4 py-3">อสม.ดูแล</th>
                                                <th className="px-4 py-3">วันนัดถัดไป</th>
                                            </tr>
                                        </thead>
                                        <tbody className="divide-y divide-gray-100 bg-white">
                                            {patients.map(p => (
                                                <tr key={p.id} className="hover:bg-blue-50 transition cursor-pointer">
                                                    <td className="px-4 py-3">
                                                        <span className={`inline-flex items-center px-2 py-1 rounded text-[10px] font-bold text-white shadow-sm ${riskInfo[p.cvdRisk].color}`}>
                                                            {p.cvdRisk === 'red' && <span className="mr-1">🚨</span>}
                                                            {p.cvdRisk.toUpperCase()}
                                                        </span>
                                                    </td>
                                                    <td className="px-4 py-3 font-semibold text-gray-800">{p.name} <span className="text-gray-500 font-normal text-[11px]">({p.age}ปี)</span></td>
                                                    <td className="px-4 py-3">
                                                        {p.diseases.length > 0 ? p.diseases.map(d => <span key={d} className="inline-block bg-gray-100 text-gray-700 text-[10px] font-medium px-1.5 py-0.5 rounded border border-gray-200 mr-1">{d}</span>) : '-'}
                                                    </td>
                                                    <td className="px-4 py-3 text-gray-700 text-xs font-medium">{p.lastBP || '-'} <span className="text-gray-400">/</span> {p.lastSugar || '-'}</td>
                                                    <td className="px-4 py-3 text-gray-600 text-xs">{p.vhvName}</td>
                                                    <td className="px-4 py-3 text-gray-600 text-xs">{p.nextAppt ? new Date(p.nextAppt).toLocaleDateString('th-TH') : '-'}</td>
                                                </tr>
                                            ))}
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            );
        };

        const App = () => {
            const [patients, setPatients] = useState(initialPatients);
            const [alerts, setAlerts] = useState([]);
            const [showRegModal, setShowRegModal] = useState(false);

            const handleAddPatient = (newPatient) => {
                setPatients([...patients, newPatient]);
                // Notify successful registration
                const newAlert = {
                    id: Date.now() + 1,
                    type: 'green',
                    patient: 'ระบบ (System)',
                    message: `ลงทะเบียนผู้ป่วยใหม่: ${newPatient.name} เรียบร้อยแล้ว ระบบบันทึกพิกัด GIS แล้ว`,
                    time: new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
                };
                setAlerts(prev => [newAlert, ...prev]);
            };

            const handleAddAlert = (alertData) => {
                const newAlert = {
                    ...alertData,
                    id: Date.now(),
                    time: new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
                };
                setAlerts(prev => [newAlert, ...prev]);
            };

            const handleClearAlert = (id) => {
                setAlerts(prev => prev.filter(a => a.id !== id));
            };

            return (
                <div className="h-screen w-full flex flex-col md:flex-row p-4 gap-4 bg-[#e2e8f0] overflow-hidden">
                    {/* Left: Dashboard Container */}
                    <div className="flex-1 h-full min-w-0 flex flex-col">
                        <Dashboard 
                            patients={patients} 
                            alerts={alerts}
                            onAddPatient={() => setShowRegModal(true)}
                            onClearAlert={handleClearAlert}
                        />
                    </div>

                    {/* Right: LINE Simulator Container */}
                    <div className="w-full md:w-[360px] lg:w-[380px] h-full flex items-center justify-center shrink-0">
                        <LineSimulator addAlert={handleAddAlert} patients={patients} />
                    </div>

                    {/* Registration Modal Overlay */}
                    {showRegModal && (
                        <RegistrationModal 
                            onClose={() => setShowRegModal(false)} 
                            onSave={handleAddPatient} 
                        />
                    )}
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
