// تاریخ در فوتر
document.getElementById('year').textContent = new Date().getFullYear();

// منوی موبایل
const menuToggle = document.getElementById('menuToggle');
const mainNav = document.getElementById('mainNav');
menuToggle.addEventListener('click', () => mainNav.classList.toggle('show'));

// فرم تماس (بدون بک‌اند واقعی — نمونه‌سازی)
function submitForm(e){
  e.preventDefault();
  const status = document.getElementById('formStatus');
  status.textContent = 'در حال ارسال...';

  // نمونه ارسال (بدون سرور): نشان دادن پیام موفق
  setTimeout(()=> {
    status.textContent = 'پیام شما با موفقیت ثبت شد. ممنون!';
    e.target.reset();
  }, 800);

  return false;
