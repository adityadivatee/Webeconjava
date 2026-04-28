# Webecon — Java SDK (v17.2.6 PRO)

Official Java SDK for the **Webecon Universal Animated Icon Engine**. 

### **1,031+ Premium Animated Icons | Professional Themes | 100% Free for Commercial Use**

Webecon is a professional-grade iconography ecosystem. This SDK allows Java developers to generate themeable, animated icon tags natively for Web applications, Spring Boot, or Android.

---

## 🚀 Quick Start

### Installation (via JitPack)

Add the JitPack repository to your `pom.xml`:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Add the dependency:
```xml
<dependency>
    <groupId>com.github.adityadivte</groupId>
    <artifactId>Webeconjava</artifactId>
    <version>v17.2.6</version>
</dependency>
```

### Usage
```java
import com.adityadivatee.Webecon.Webecon;

// Generate a high-performance icon tag
String icon = Webecon.icon("rocket")
                     .size(64)
                     .theme("shine")
                     .trigger("hover")
                     .build();

System.out.println(icon); 
// Output: <webecon-icon name='rocket' size='64' ...></webecon-icon>
```

---

## 🌟 Key Features
- **✨ Professional Themes**: Shine (Glossy), Duo Tone, Glitch, Neon, and Glassmorphism.
- **🎨 Dual-Color System**: Full support for Primary and Secondary branding colors.
- **🎬 20+ Motion Presets**: Pulse, Spin, Jello, Rubber-Band, and more.
- **🦾 Enterprise Ready**: Strongly typed, high-performance icon generation.

---

## 📝 Commercial License
Webecon is 100% Free for commercial projects. Standalone resale of the icons is prohibited.

Produced by **Aditya Divte Production**  
Official Website: [adityadivte.com](https://adityadivte.com)  
Visit - [webecon.adityadivte.com](https://webecon.adityadivte.com/) for more info