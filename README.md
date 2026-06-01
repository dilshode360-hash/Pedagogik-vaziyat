import streamlit as st

# Sahifa sozlamalari (Dizayn va sarlavha)
st.set_page_config(page_title="Pedagogik Strateg", page_icon="📚", layout="centered")

# Sarlavha va vizual bezak
st.title("📚 Pedagogik Strateg: Professional")
st.markdown("---")

# O'yin holatini xotirada saqlash (Session State)
if "respect" not in st.session_state:
    st.session_state.respect = 50
if "progress" not in st.session_state:
    st.session_state.progress = 50
if "current_step" not in st.session_state:
    st.session_state.current_step = "qadam_1"

# Ballar paneli (Chiroyli widgetlar)
col1, col2 = st.columns(2)
with col1:
    st.metric(label="⭐ O'qituvchi Obro'si", value=f"{st.session_state.respect}/100")
with col2:
    st.metric(label="📚 Dars Unumi", value=f"{st.session_state.progress}/100")

st.markdown("---")

# Syujetlar va qadamlar bazasi
scenes = {
    "qadam_1": {
        "text": "### **[1-QADAM]** Dars boshlandi. O'quvchingiz Azim telefon o'ynab o'tiribdi. Buyrug'ingizga 'Hozir tugataman' deb e'tiroz bildirdi. Nima qilasiz?",
        "choices": [
            ("Baqirib, telefonni stolga qo'yishni talab qilish", "qadam_2_agressiv", -10, -5),
            ("Yaqiniga borib, ovozini pastlatib sababini so'rash", "qadam_2_empatik", +10, 0),
            ("Sinfga qarab hazil aralash ogohlantirish", "qadam_2_humor", +5, +5),
            ("Indamay doskaga qiyin masala yozishni boshlash", "qadam_2_strategik", 0, +10)
        ]
    },
    "qadam_2_agressiv": {
        "text": "### **[2-QADAM]** Siz baqirdingiz. Azim sizga jerkib javob qaytardi: 'Nega faqat menga baqirasiz, boshqalar ham o'ynayaptiku!' Sinfda shovqin ko'tarildi.",
        "choices": [
            ("Uni sinfdan haydash bilan tahdid qilish", "qadam_3_agr_tahdid", -15, -10),
            ("Ovozni pasaytirib, qoidalarni eslatish", "qadam_3_agr_bosiq", +5, +5),
            ("Kundaligiga yoki jurnalga '2' qo'yish", "qadam_3_agr_jurnal", 0, -5),
            ("Darhol direktor o'rinbosarini chaqirtirish", "qadam_3_agr_direktor", -5, -15)
        ]
    },
    "qadam_2_empatik": {
        "text": "### **[2-QADAM]** Past ovozda gaplashdingiz. Azim pichirlab: 'Ustoz, onam shifoxonada edilar, operatsiya natijasini kutyapman', dedi.",
        "choices": [
            ("Unga darsdan chiqib qo'ng'iroq qilishga ruxsat berish", "qadam_3_emp_ruxsat", +20, +5),
            ("Telefonni ovozsizga qo'yib, stol ustida qoldirish", "qadam_3_emp_stol", +15, +10),
            ("Sinf oldida uni yupatib, darsni to'xtatish", "qadam_3_emp_toxtash", +5, -15),
            ("Ishonmay, baribir telefonni sumkasiga soldirish", "qadam_3_emp_qatfiy", -10, +5)
        ]
    },
    "qadam_2_humor": {
        "text": "### **[2-QADAM]** Hazilingizga hamma kuldi. Azim uyalib ketdi, lekin telefonni qo'lida ushlab turibdi, darsga ham e'tibor bermayapti.",
        "choices": [
            ("Hazilni davom ettirib uni doskaga chaqirish", "qadam_3_hum_doska", +10, +15),
            ("'Bo'ldi hazil tugadi, endi darsga' deb jiddiylashish", "qadam_3_hum_jiddiy", +5, +10),
            ("Yana bitta kulgili latifa aytib berish", "qadam_3_hum_latifa", 0, -20),
            ("Telefonini kulgi ostida olib qo'yish", "qadam_3_hum_olish", -5, +5)
        ]
    },
    "qadam_2_strategik": {
        "text": "### **[2-QADAM]** Doskadagi qiyin masala butun sinfni, jumladan Azimni ham qiziqtirib qo'ydi. U telefonni sekin chetga surdi.",
        "choices": [
            ("Azimni aynan shu masalani yechishga chaqirish", "qadam_3_str_doska", +15, +20),
            ("Masalani jamoaviy (guruh bo'lib) yechishni buyurish", "qadam_3_str_guruh", +10, +15),
            ("Faqat telefonda o'tirganlar uchun alohida test tarqatish", "qadam_3_str_test", +5, +10),
            ("Azimga e'tibor bermay, darsni tezlashtirish", "qadam_3_str_tezlik", -5, +5)
        ]
    },
    "qadam_3_agr_tahdid": {
        "text": "### **[3-QADAM]** Haydash tahdididan so'ng Azim sumkasini yig'ishtirib: 'Ketaman unda!' deb eshikka qarab yurdi.",
        "choices": [
            ("Yo'lini to'sib, qattiq ushlab qolish", "qadam_4_agr_kuch", -20, -10),
            ("Sinfdoshlaridan uni to'xtatishni so'rash", "qadam_4_agr_sinf", -10, -15),
            ("Xotirjamlik bilan ketishiga ruxsat berish", "qadam_4_agr_ketish", -15, -20),
            ("Ohangni o'zgartirib, uni joyiga o'tirishga ko'ndirish", "qadam_4_agr_kondirish", +10, +5)
        ]
    },
    "qadam_3_emp_ruxsat": {
        "text": "### **[3-QADAM]** Azim yo'lakka chiqib gaplashib qaytdi va: 'Ustoz, hammasi yaxshi ekan, rahmat!' deb darsga tayyorlandi. Ammo sinf chalg'imoqda.",
        "choices": [
            ("Azimga yangi mavzuni tezda tushuntirish", "qadam_4_emp_tushuntirish", +10, +15),
            ("Sinfga oila muqaddasligi haqida qisqa tarbiyaviy soat o'tish", "qadam_4_emp_tarbiya", +15, -10),
            ("Darhol dars bo'yicha mustaqil ish berish", "qadam_4_emp_mustaqil", +5, +20),
            ("Azimni dars oxirigacha erkin qo'yish", "qadam_4_emp_erkin", +5, -5)
        ]
    },
    "qadam_3_hum_doska": {
        "text": "### **[3-QADAM]** Doskaga chiqqan Azim savolga qisman javob berdi, lekin u baribir dars mavzusidan biroz orqada qolgan edi.",
        "choices": [
            ("Unga yordam berib, mavzuni tushuntirish", "qadam_4_hum_yordam", +15, +15),
            ("Xatosini sinf oldida kulgiga olish", "qadam_4_hum_masxara", -25, -10),
            ("Yaxshi harakati uchun rag'batlantiruvchi ball berish", "qadam_4_hum_ragbat", +10, +5),
            ("Uni joyiga o'tqazib, boshqa o'quvchini chiqarish", "qadam_4_hum_boshqa", 0, +10)
        ]
    },
    "qadam_3_str_doska": {
        "text": "### **[3-QADAM]** Azim doskadagi qiyin masalani yechishga urinyapti. Butun sinf uni diqqat bilan kuzatmoqda. Muhit juda jiddiy.",
        "choices": [
            ("Unga masalani oxirigacha yechishga qo'yib berish", "qadam_4_str_oxiri", +10, +15),
            ("Agar qiynalsa, unga yo'nalish beruvchi savollar berish", "qadam_4_str_yonalish", +15, +20),
            ("Sinfdan kim unga yordamga chiqishini so'rash", "qadam_4_str_yordamchi", +10, +10),
            ("Vaqt ketayotgani sababli uni joyiga o'tqazish", "qadam_4_str_joyi", -5, +5)
        ]
    },
    "qadam_4_agr_kondirish": {
        "text": "### **[4-QADAM]** Azim joyiga o'tirdi, lekin asabiy. U darsni tinglamayapti, sizga nisbatan norozilik kayfiyatida.",
        "choices": [
            ("Darsdan so'ng qolishini va yakkama-yakka gaplashishni aytish", "qadam_5_yakun_pasi", +10, +5),
            ("Unga e'tibor bermay darsni yakunlash", "qadam_5_yakun_neytral", -5, 0),
            ("Yana darsda qayta unga tanbeh berish", "qadam_5_yakun_yomon", -15, -10),
            ("Unga dars yuzasidan oson savol berib vaziyatni tiklash", "qadam_5_yakun_yaxshi", +15, +10)
        ]
    },
    "qadam_4_emp_tushuntirish": {
        "text": "### **[4-QADAM]** Siz unga mavzuni alohida tushuntirdingiz, u barchasini a'lo darajada tushunib yetdi va topshiriqlarni bajara boshladi.",
        "choices": [
            ("Uni butun sinfga namuna qilib ko'rsatish", "qadam_5_final_super", +20, +15),
            ("Oddiy rejimda darsni davom ettirib yakunlash", "qadam_5_final_normal", +10, +10),
            ("Boshqa o'quvchilarga ham telefonga ruxsat berish", "qadam_5_final_tartibsiz", -30, -20),
            ("Azimga qo'shimcha qiyin vazifalar yuklash", "qadam_5_final_qiyin", +5, +15)
        ]
    },
    "qadam_4_str_yonalish": {
        "text": "### **[4-QADAM]** Sizning yo'naltiruvchi savollaringiz yordamida Azim masalani mukammal yechdi. Sinf uni qarsaklar bilan taqdirladi.",
        "choices": [
            ("Azimga yuqori baxo qo'yib, darsni yakunlash", "qadam_5_final_pedagog", +25, +25),
            ("Telefon qoidasini hamma uchun qayta eslatib qo'yish", "qadam_5_final_intizom", +15, +15),
            ("Mavzuni mustahkamlash uchun yangi mavzuga o'tish", "qadam_5_final_ilm", +5, +20),
            ("Azimdan darsni tushuntirib berishini so'rash", "qadam_5_final_lider", +20, +10)
        ]
    }
}

endings = {
    "qadam_4_agr_kuch": "❌ **YAKUN:** Kuch ishlatish va janjal! Maktab rahbariyati va ota-onalar aralashdi. Obro'ingizga putur yetdi.",
    "qadam_4_agr_sinf": "⚠️ **YAKUN:** Sinf bo'lindi. O'quvchilar sizni darsni boshqara olmaydi deb hisoblashmoqda. Intizom sust.",
    "qadam_4_agr_ketish": "❌ **YAKUN:** O'quvchi darsni tashlab ketdi. Uning xavfsizligi uchun siz javobgarsiz. Jiddiy pedagogik mag'lubiyat.",
    "qadam_3_agr_bosiq": "⚠️ **YAKUN:** Vaziyat qisman barqarorlashdi, lekin dars vaqti asabiy va samarasiz o'tdi.",
    "qadam_3_agr_jurnal": "📉 **YAKUN:** Quruq jazo! O'quvchi darsga nisbatan nafrat his qildi va fandan butunlay ko'ngli sovidi.",
    "qadam_3_agr_direktor": "⚠️ **YAKUN:** Ma'muriyat aralashdi, Azim jazolandi. Lekin siz sinfda o'z mustaqilligingizni yo'qotdingiz.",
    "qadam_3_emp_stol": "✅ **YAKUN:** Muvozanat saqlandi. O'quvchi ham mamnun, intizom ham o'z joyida qoldi.",
    "qadam_3_emp_toxtash": "⚠️ **YAKUN:** Sinfda dars qolib ketdi, faqat his-tuyg'ularga berildingiz. Ta'lim sifati yutqazdi.",
    "qadam_3_emp_qatfiy": "📉 **YAKUN:** Shafqatsizlik. O'quvchi sizdan xafa bo'ldi, dars samaradorligi deyarli nolga teng bo'ldi.",
    "qadam_3_hum_jiddiy": "✅ **YAKUN:** Yaxshi natija. Hazil o'z o'rnida qo'llanildi va dars reja bo'yicha yakunlandi.",
    "qadam_3_hum_latifa": "❌ **YAKUN:** Dars masxarabozlikka aylandi. Sinfda o'tqizgan obro'ingiz qolmadi.",
    "qadam_3_hum_olish": "⚠️ **YAKUN:** Qo'pol kuch ishlatmasangiz ham, o'quvchi baribir ichida norozilik saqlab qoldi.",
    "qadam_4_hum_masxara": "❌ **YAKUN:** Psixologik travma! O'quvchini hamma oldida kamsitdingiz. Professionalizm qoidalariga zid.",
    "qadam_4_hum_yordam": "✅ **YAKUN:** Do'stona yondashuv. Azim endi sizni eng sevimli ustozi deb biladi.",
    "qadam_4_hum_ragbat": "✅ **YAKUN:** Pozitiv muhit. O'quvchilar rag'bat uchun harakat qila boshladilar.",
    "qadam_4_hum_boshqa": "⚠️ **YAKUN:** Azim chetda qoldi, muammo shunchaki maskalandi, tubdan hal bo'lmadi.",
    "qadam_3_str_guruh": "⭐ **YAKUN:** Ajoyib! Jamoaviy ish sababli fardiy nizolar unutilib, hamma ilmga berildi.",
    "qadam_3_str_test": "✅ **YAKUN:** Individual yondashuv foni ostida dars qat'iy nazoratga olindi.",
    "qadam_3_str_tezlik": "⚠️ **YAKUN:** Sinfning tezkor qismi yetib oldi, ammo Azim va boshqa sust o'quvchilar ortda qolib ketdi.",
    "qadam_4_str_oxiri": "✅ **YAKUN:** Strategik g'alaba. Dars o'z vaqtida va yuqori samaradorlik bilan tugadi.",
    "qadam_4_str_joyi": "⚠️ **YAKUN:** O'quvchining ishtiyoqi so'ndi, dars chala qoldi.",
    "qadam_5_yakun_pasi": "✅ **YAKUN:** Muammo darsdan tashqarida madaniyatli hal etildi. Dars jarayoni zarar ko'rmadi.",
    "qadam_5_yakun_neytral": "⚠️ **YAKUN:** Sovuq urush. Sinfda og'ir muhit dars oxirigacha saqlanib qoldi.",
    "qadam_5_yakun_yomon": "❌ **YAKUN:** Takroriy nizo darsni butunlay barbod qildi. Direktor xonasiga yo'l oldingiz.",
    "qadam_5_yakun_yaxshi": "⭐ **YAKUN:** Kompromis topildi. O'quvchi intizomga qaytdi, dars muvaffaqiyatli yakunlandi.",
    "qadam_5_final_super": "🏆 **MUKAMMAL YAKUN:** Siz nafaqat zo'r pedagog, balki buyuk psixologsiz! Sinf va Azim sizdan minnatdor.",
    "qadam_5_final_normal": "✅ **YAKUN:** Standart dars. Muammo bosiqlik bilan bartaraf etildi.",
    "qadam_5_final_tartibsiz": "❌ **YAKUN:** Anarxiya! Barcha telefonini chiqardi, sinf butunlay buzildi.",
    "qadam_5_final_qiyin": "✅ **YAKUN:** Bilimga yo'naltirilgan dars. O'quvchi charchadi, lekin ko'p narsani o'rgandi.",
    "qadam_5_final_pedagog": "🥇 **OLIY DARAJALI PEDAGOGIK G'ALABA:** Intizom ilm orqali o'rnatildi, dars samaradorligi 100% ga yetdi.",
    "qadam_5_final_intizom": "✅ **YAKUN:** Tizimli tartib. Sinfda dars qoidalari qat'iylashdi.",
    "qadam_5_final_ilm": "✅ **YAKUN:** Dars intensiv davom etdi, yuqori natijaga erishildi.",
    "qadam_5_final_lider": "⭐ **YAKUN:** O'quvchining liderlik qobiliyati ochildi, u darsda sizga asosiy ko'makchiga aylandi."
}

# O'yin mantiqiy qismi
current = st.session_state.current_step

if current in scenes:
    scene = scenes[current]
    st.markdown(scene["text"])
    
    # Tanlovlar tugmalari
    for text, next_step, r_mod, p_mod in scene["choices"]:
        if st.button(text, use_container_width=True):
            st.session_state.respect = max(0, min(100, st.session_state.respect + r_mod))
            st.session_state.progress = max(0, min(100, st.session_state.progress + p_mod))
            st.session_state.current_step = next_step
            st.rerun()
else:
    # Yakun
    final_text = endings.get(current, "O'yin yakunlandi.")
    st.info(final_text)
    st.subheader(f"Yakuniy natija — Obro': {st.session_state.respect} | Dars unumi: {st.session_state.progress}")
    
    if st.button("🔄 Qaytadan boshlash", type="primary"):
        st.session_state.respect = 50
        st.session_state.progress = 50
        st.session_state.current_step = "qadam_1"
        st.rerun()
# Pedagogik-vaziyat
