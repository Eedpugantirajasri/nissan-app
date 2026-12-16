
<template>
  <footer class="nissan-footer">
    <div class="footer-columns">
      <div class="footer-column">
        <h3>Test Site - Nissan</h3>

        <a href="tel:7037839572" class="contact-button">
          ☎ &nbsp; Contact Us
        </a>

        <p>13825 Sunrise Valley Dr, Herndon, VA 20171</p>
        <p>Sales: 703-783-9572</p>
        <p>Service: 703-783-9571</p>
        <p>Template: Frame</p>

        <div class="social-icons">
          <a href="#" aria-label="Facebook">f</a>
          <a href="#" aria-label="Instagram">◎</a>
          <a href="#" aria-label="X">𝕏</a>
          <a href="#" aria-label="YouTube">▶</a>
        </div>

        <div class="social-icons second-row">
          <a href="#" aria-label="Facebook" class="facebook-red">f</a>
          <a href="#" aria-label="YouTube">▶</a>
        </div>
      </div>

      <div class="footer-column">
        <h3>Inventory</h3>
        <a href="#">Used Vehicles</a>
        <a href="#">Certified Vehicles</a>
        <a href="#">Vehicles Under $15K</a>
        <a href="#">New Vehicles</a>
      </div>

      <div class="footer-column">
        <h3>Service</h3>
        <a href="#">Schedule Service</a>
        <a href="#">Service Specials</a>
      </div>

      <div class="footer-column">
        <h3>Financing</h3>
        <a href="#">Apply for Financing</a>
        <a href="#">Value My Trade</a>
        <a href="#">Get Pre-Qualified</a>
      </div>

    </div>

    <div class="footer-bottom">

      <div class="legal-links">
        <span>Test Site - Nissan</span>
        <a href="#">Privacy Policy</a>
        <a href="#">Terms Of Use</a>
        <a href="#">Sitemap</a>
        <a href="#">Sitemap Html</a>
        <a href="#">Contact Us</a>
        <a href="#">Nissan USA</a>
        <a href="#">Opt-Out</a>
      </div>

      <div class="copyright">
        Website by <a href="#">Team Velocity®</a> -
        Fueled by Apollo® | Copyright ©2026
      </div>

    </div>
  </footer>
</template>

<style scoped>
.nissan-footer {
  width: 100%;
  max-width: none;
  min-height: 430px;
  background: #fff;
  color: #000;
  padding: 10px 28px 12px;
  margin: 0;
  font-family: Arial, sans-serif;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.footer-columns {
  display: grid;
  grid-template-columns: 1.15fr 1.1fr 1.1fr 1.1fr;
  width: 100%;
  gap: 30px;
}

.footer-column {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.footer-column h3 {
  font-size: 20px;
  font-weight: 400;
  margin: 0 0 18px;
  color: #000;
}

.footer-column p,
.footer-column > a:not(.contact-button) {
  font-size: 14px;
  color: #000;
  margin: 0 0 10px;
  text-decoration: none;
  line-height: 1.4;
}

.contact-button {
  display: inline-block;
  background: #000;
  color: #fff;
  text-decoration: none;
  padding: 9px 13px;
  font-size: 15px;
  font-weight: bold;
  margin-bottom: 18px;
}

.social-icons {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-top: 5px;
}

.social-icons a {
  width: 39px;
  height: 39px;
  border: 2px solid #ddd;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #000;
  text-decoration: none;
  font-size: 20px;
  font-weight: bold;
}

.social-icons .facebook-red {
  color: #e60023;
}

.second-row {
  margin-top: 14px;
}

.footer-bottom {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  font-size: 12px;
}

.legal-links {
  display: flex;
  align-items: center;
  gap: 9px;
  white-space: nowrap;
}

.legal-links a,
.copyright a {
  color: #000;
  text-decoration: underline;
}

.copyright {
  text-align: right;
  white-space: nowrap;
}

@media (max-width: 768px) {
  .footer-columns {
    grid-template-columns: repeat(2, 1fr);
    row-gap: 30px;
  }

  .footer-bottom {
    margin-top: 35px;
    align-items: flex-start;
    flex-direction: column;
  }

  .legal-links {
    flex-wrap: wrap;
    white-space: normal;
  }

  .copyright {
    text-align: left;
    white-space: normal;
  }
}

@media (max-width: 480px) {
  .nissan-footer {
    padding: 20px;
  }

  .footer-columns {
    grid-template-columns: 1fr;
    row-gap: 30px;
  }

  .footer-bottom {
    margin-top: 35px;
  }
}
</style>