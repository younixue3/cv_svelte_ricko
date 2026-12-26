<script lang="ts">
  import { onMount } from 'svelte';
  import { browser } from '$app/environment';
  import PopUpImage from './Component/PopUpImage.svelte';
  import ProjectGallery from './Component/ProjectGallery.svelte';
  import SupportButton from './Component/SupportButton.svelte';

  import logo from '$lib/asset/rmbg.png';
  import cert1 from '$lib/asset/cert1.png';
  import cert2 from '$lib/asset/cert2.png';
  import cert3 from '$lib/asset/cert3.png';
  import cert4 from '$lib/asset/cert4.png';
  import cert5 from '$lib/asset/cert5.png';
  import cert6 from '$lib/asset/cert6.png';
  import cert7 from '$lib/asset/cert7.png';
  import disperindagkop from '$lib/asset/disperindagkop.jpeg';
  import esinta from '$lib/asset/esinta.jpeg';
  import hbics from '$lib/asset/hbics.jpg';
  import onedata from '$lib/asset/onedata.jpeg';
  import sipenggaji from '$lib/asset/sipenggaji.jpeg';
  import panglima from '$lib/asset/panglima.jpeg';
  import portal from '$lib/asset/portal.jpeg';
  import sinazwa from '$lib/asset/sinazwa.jpeg';
  import onjourney from '$lib/asset/onjourney.jpeg';
  import sppdigital from '$lib/asset/spp-digital-system.png';
  import infratech from '$lib/asset/infratech.png';
  import basuhyuk from '$lib/asset/basuhyuk-mobile.jpeg';
  import keikoJulia from '$lib/asset/keiko-julia.png';
  import xyStudio from '$lib/asset/xy-studio.png';
  import helloElisa from '$lib/asset/cv-noor-elisa.png';
  import jelaskanCaranya from '$lib/asset/jelaskan-caranya.png';
  import solarcell from '$lib/asset/solarcell.png';
  import jelaskanCaranya2 from '$lib/asset/jelaskancaranya_2.png';
  import sds1 from '$lib/asset/sds_school_digital_system_1.png';
  import sds2 from '$lib/asset/sds_school_digital_system_2.png';
  import ngomonginit1 from '$lib/asset/ngomonginit_1.png';
  import ngomonginit2 from '$lib/asset/ngomonginit_2.png';
  import juheunhwa from '$lib/asset/juheunhwa.png';

  let heroRef!: HTMLElement;
  let expRef!: HTMLElement;
  let skillRef!: HTMLElement;
  let eduRef!: HTMLElement;
  let projectRef!: HTMLElement;
  let certRef!: HTMLElement;
  let galleryComp!: { open: (imgList: string[], startIndex?: number, altText?: string) => void };

  onMount(async () => {
    if (!browser) return;

    const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    if (prefersReduced) return;

    const { gsap } = await import('gsap');
    const { ScrollTrigger } = await import('gsap/ScrollTrigger');
    gsap.registerPlugin(ScrollTrigger);

    gsap.fromTo(heroRef,
      { opacity: 0, y: 40 },
      { opacity: 1, y: 0, duration: 0.9, ease: 'power2.out', clearProps: 'transform' }
    );

    [expRef, skillRef, eduRef, projectRef, certRef].forEach((ref) => {
      if (!ref) return;
      const cards = ref.querySelectorAll('.gsap-card');
      if (!cards.length) return;
      gsap.fromTo(cards,
        { opacity: 0, y: 36 },
        {
          opacity: 1,
          y: 0,
          duration: 0.6,
          stagger: 0.08,
          ease: 'power2.out',
          clearProps: 'transform',
          scrollTrigger: {
            trigger: ref,
            start: 'top 85%',
            once: true,
          },
        }
      );
    });
  });

  const accentColors = [
    'from-indigo-500 to-purple-500',
    'from-emerald-500 to-teal-500',
    'from-blue-500 to-cyan-500',
    'from-orange-500 to-amber-500',
    'from-rose-500 to-pink-500',
    'from-violet-500 to-purple-500',
    'from-sky-500 to-indigo-500',
  ];

  const experiences = [
    {
      company: 'Golden Season Hotel',
      location: 'Samarinda, Indonesia',
      roles: [
        { title: 'Information Technology Supervisor', period: 'Aug 2026 - Present', highlights: [
          'Developed the attendance workflow around fingerprint device data (Excel/CSV), validating punches, matching them to staff records, and producing daily attendance plus complete reports.',
          'Reduced the manual scanlog cycle from about 7 days to 1-2 hours per cycle for data extraction and full employee attendance analysis — roughly 97% less processing time on a standard 8-hour workday.',
          'Streamlined the creation of berita acara (official meeting records), leave, and permission documents through the system, with complete data entry and fewer manual errors.',
          'Built an internal information channel, including an internal FAQ, so staff can find answers faster.',
          'Maintained HR master data (staff, groups, shifts, schedules, leave requests, shift swaps) and supported digital signing, PDF output, and QR verification for official documents.',
          'Maintained gym member data, the POS terminal, and public content including packages, promotions, articles, and FAQs.',
          'Monitored the system, resolved issues, managed accounts and access, and worked with non-technical staff to keep data accurate.',
        ]},
      ],
      tools: ['PHP', 'Laravel', 'MySQL', 'SQLite', 'REST API', 'Astro', 'React', 'Excel/CSV', 'PDF', 'QR Verification', 'Git', 'MikroTik', 'Ruijie', 'PABX', 'IT Support & Smart Door Lock'],
    },
    {
      company: 'NgomonginIT.com',
      location: 'Samarinda, Indonesia',
      roles: [
        { title: 'Founder', period: 'Apr 2025 - Present', highlights: [
          'Founded and lead NgomonginIT, a technology platform for digital products, technical knowledge sharing, and software development services.',
          'Define company vision, product strategy, and roadmap while leading end-to-end delivery from requirements to deployment.',
          'Design and build scalable web applications, collaborate with clients on technical solutions, and maintain code quality through best practices.',
        ]},
        { title: 'Author', period: 'Sep 2025 - Present', highlights: [
          'Research emerging technologies and publish technical articles on web development, backend/frontend engineering, cloud, and developer tools.',
          'Produce educational short-form content and turn complex topics into practical learning resources for the developer community.',
          'Manage website content, SEO, Google AdSense, and monetization; published 4,000+ article reads, 70,000+ video views, and grew 150+ followers.',
        ]},
      ],
      tools: ['Django', 'Python', 'Nginx', 'Ubuntu', 'SEO', 'Google Analytics', 'Google Tag Manager', 'Google AdSense', 'Microsoft Clarity', 'Content Strategy'],
    },
    {
      company: 'Keiko Julia Jewelry',
      location: 'Singapore (Remote)',
      roles: [
        { title: 'Full-Stack Developer', period: 'Oct 2025 - Jun 2026', highlights: [
          'Built official website with Next.js, React, Tailwind, Firebase; raised PageSpeed 49 to 81+ via WebP, caching, Core Web Vitals.',
          'Implemented seasonal themes, dynamic SEO, cart system, Google-login RBAC, product-variant manager, Shopee-Express logistics, FCM.',
          'Enhanced Android app stability; fixed NPM/TS issues, prepared Play & App Store pipelines.',
          'Migrated Firebase to Vercel; restructured image & DB storage; added audit logs & secure de-activation.',
          'Deployed email-blast system with template editor, SPF, SMTP migration; weekly campaigns drove measurable conversion lifts.',
          'Tracked user behavior via Microsoft Clarity heatmaps; delivered monthly insight reports reducing UX friction.',
          'Collaborated with Management & Marketing on roadmap, product execution, and secure handover protocols.',
        ]},
      ],
      tools: ['Next.js', 'React', 'TypeScript', 'Tailwind CSS', 'Firebase', 'Vercel', 'FCM', 'Google Login/RBAC', 'Microsoft Clarity', 'SEO', 'Android'],
    },
    {
      company: 'Expertri',
      location: 'Samarinda',
      roles: [
        { title: 'Software Engineer', period: 'Apr 2025 - Sep 2025', highlights: [
          'Engineered custom Odoo ERP modules that streamlined business processes for clients.',
          'Architected robust infrastructure reducing system downtime and improving response time.',
        ]},
        { title: 'Junior Software Engineer', period: 'Jan 2025 - Apr 2025', highlights: [
          'Implemented Python integration scripts automating data sync, reducing manual data entry by 75%.',
          'Optimized Odoo ERP modules accelerating reporting by 35%, enabling real-time BI.',
        ]},
      ],
      tools: ['Python', 'Odoo ERP', 'PostgreSQL', 'Integration Scripts', 'Linux', 'Business Intelligence'],
    },
    {
      company: 'Panglima Propertindo',
      location: 'Yogyakarta (Remote)',
      roles: [
        { title: 'Frontend Developer', period: 'Jan 2024 - Apr 2025', highlights: [
          'Engineered responsive interfaces with Next.js and React, increasing engagement and reducing bounce rates.',
          'Implemented ShadCN UI components accelerating development cycles.',
          'Conducted 15+ on-site workflow inspections; optimizations significantly increased field productivity.',
          'Designed training programs for field officers, reducing support tickets within 3 months.',
          'Created data-driven reports guiding strategic improvements, increasing system adoption rates.',
          'Established API integration protocols with backend teams reducing bottlenecks.',
        ]},
      ],
      tools: ['Next.js', 'React', 'TypeScript', 'Tailwind CSS', 'ShadCN UI', 'REST API', 'Figma'],
    },
    {
      company: 'Universitas Muhammadiyah Kalimantan Timur',
      location: 'Samarinda',
      roles: [
        { title: 'Software Developer', period: 'Jun 2022 - Dec 2024', highlights: [
          'Spearheaded university applications digitizing administrative processes.',
          'Implemented TypeScript across projects decreasing bugs and improving maintainability.',
        ]},
        { title: 'Software Developer (Freelance)', period: 'Jul 2020 - Jun 2022', highlights: [
          'Full-Stack Development with Vue.js, TailwindCSS, and Django.',
          'Developed "D3 Tracer Study" application system.',
        ]},
      ],
      tools: ['Vue.js', 'Django', 'Python', 'TypeScript', 'Tailwind CSS', 'PostgreSQL', 'REST API'],
    },
    {
      company: 'On-Journey.id',
      location: 'Bali (Remote)',
      roles: [
        { title: 'Back-end Developer', period: 'Feb 2021 - Jan 2024', highlights: [
          'Developed backend itinerary feature enabling dynamic trip planning and scheduling.',
          'Built product catalog system with search and filtering capabilities for travel packages.',
          'Designed and implemented admin dashboard for managing platform content and user data.',
          'Contributed to frontend development with Vue.js including itinerary UI, admin form inputs, review and rating features on catalog.',
        ]},
      ],
      tools: ['Django', 'Django REST Framework', 'Vue.js', 'Nuxt.js', 'Firebase', 'PostgreSQL', 'Tailwind CSS'],
    },
    {
      company: 'Yayasan Tunas Cahaya Bangsa',
      location: 'Balikpapan (Hybrid)',
      roles: [
        { title: 'IT & Web Developer', period: 'Sep 2021 - Jul 2023', highlights: [
          'Built employee check-in/check-out system for managing staff entry and exit permits.',
          'Redesigned company profile website with modern UI and improved user experience.',
          'Prepared graduation events and major school events as IT Support, setting up operator devices and serving as media operator.',
          'Set up and managed media operators for music and subtitles during school events.',
          'Provided IT support for maintenance of school PCs and laptops.',
          'Collaborated with ICT staff on network testing and maintenance across the foundation.',
        ]},
      ],
      tools: ['Laravel', 'PHP', 'Vue.js', 'MySQL', 'PC/Laptop Maintenance', 'LAN/Network Maintenance', 'IT Support'],
    },
  ];

  const education = [
    { school: 'Universitas Muhammadiyah Kalimantan Timur', degree: 'S1 Teknik Informatika', period: 'Sep 2020 - Present', icon: 'fa-graduation-cap' },
    { school: 'SMK Negeri 7 Samarinda', degree: 'Computer Software Engineering', period: 'Sep 2016 - 2019', icon: 'fa-school' },
  ];

  const portfolio = [
    { title: 'Juheunhwa', subtitle: 'Korean Botanical Body Care E-Commerce', period: 'Jan 2026 - Jul 2026', desc: 'Premium e-commerce store for Korean botanical body care, harnessing the wisdom of Hanbang herbal medicine. Features curated collections of body lotions, shower gels, and scrubs with botanical formulations designed to rejuvenate skin and soothe senses.', image: juheunhwa, gallery: [juheunhwa], link: 'https://juheunhwa.com', tech: ['Next.js', 'React', 'Firebase', 'Tailwind CSS', 'Google Analytics', 'Google Tag Manager', 'Vercel'] },
    { title: 'Ngomonginit.com', subtitle: 'Tech Blog & Digital Solutions', period: '2025 - Present', desc: 'Blog, products, and digital solutions covering programming, software engineering, digital products, and technology trends. Provides technical articles, free consultation, and digital product development services with a strategic approach from idea to execution.', image: ngomonginit1, gallery: [ngomonginit1, ngomonginit2], link: 'https://ngomonginit.com', tech: ['Django', 'Python', 'Nginx', 'Ubuntu', 'PWA', 'Google Analytics', 'Google Tag Manager', 'Microsoft Clarity'] },
    { title: 'SolarCell', subtitle: 'Solar Energy Landing Page', period: 'Jul 2026', desc: 'Modern landing page for solar energy solutions built with Astro JS and Tailwind CSS, showcasing clean energy products with a responsive and performant design.', image: solarcell, gallery: [solarcell], link: 'https://solarcell-beryl.vercel.app/', tech: ['Astro JS', 'Tailwind CSS'] },
    { title: 'Hello Elisa', subtitle: 'Portfolio Website', period: 'Jun 2026', desc: 'Elegant portfolio website with immersive GSAP scroll animations and a clean, minimal Astro JS architecture for optimal performance.', image: helloElisa, gallery: [helloElisa], link: 'https://hello-elisa.vercel.app/', tech: ['Astro JS', 'GSAP'] },
    { title: 'Jelaskan Caranya', subtitle: 'How-to Guide Platform', period: 'Mar 2026', desc: 'Step-by-step guide platform built with Astro JS and React, featuring a clean Shadcn UI design system and responsive Tailwind CSS styling.', image: jelaskanCaranya, gallery: [jelaskanCaranya, jelaskanCaranya2], link: 'https://jelaskan-caranya.vercel.app/', tech: ['Astro JS', 'React', 'Tailwind CSS', 'Shadcn UI'] },
    { title: 'Infratech', subtitle: 'Infrastructure Management', period: '2026', desc: 'Comprehensive platform for managing infrastructure projects and assets, featuring inventory tracking, maintenance scheduling, work order management, and data-driven reporting dashboards. Built to streamline operational workflows.', image: infratech, gallery: [infratech], link: 'https://infratechnetwork.com/', tech: ['Laravel', 'Tailwind CSS', 'MySQL'] },
    { title: 'SDS School Digital Systems', subtitle: 'School Digital Platform', period: '2026', desc: 'Digital platform for school ecosystem transformation. Integrated management, guaranteed data security, multi-channel notifications (WhatsApp & Email), digital attendance, online student admission, computer-based testing (CBT), and real-time financial reports for the entire academic community.', image: sds1, gallery: [sds1, sds2], link: 'https://spp-digital-system.vercel.app/', tech: ['Golang', 'Nuxt.js', 'PostgreSQL', 'Finance Skill'] },
    { title: 'Basuhyuk Mobile', subtitle: 'Laundry Service App', period: '2026', desc: 'On-demand laundry service mobile application connecting customers with local laundry providers. Features real-time order tracking, scheduled pickup/delivery, integrated payment gateway, and provider management for a seamless service experience.', image: basuhyuk, gallery: [basuhyuk], link: '#', tech: ['Golang', 'GoFiber', 'React Native', 'Tailwind CSS', 'PostgreSQL'] },
    { title: 'Keiko Julia', subtitle: 'Keiko Julia Prototype', period: 'Sep 2025', desc: 'Designed the Keiko Julia website, serving as the benchmark reference for SEO results on the current Keiko Julia site.', image: keikoJulia, gallery: [keikoJulia], link: 'https://keikojulia-astro.vercel.app/', tech: ['Astro JS', 'GSAP', 'Tailwind CSS', 'Shadcn UI', 'Firebase'] },
    { title: 'XY Studio', subtitle: 'Creative Studio Profile', period: 'Mei 2025', desc: 'Multi-framework Astro project showcasing a creative studio profile with Svelte, Vue, and React components, powered by Golang PocketBase backend for content management.', image: xyStudio, gallery: [xyStudio], link: 'https://xystudio-id.vercel.app/', tech: ['Astro JS', 'Svelte', 'Vue', 'React', 'Tailwind CSS', 'Golang', 'PocketBase'] },
    { title: 'SI-Penggaji', subtitle: 'Payroll System', period: 'Jan 2025 - Present', desc: 'Comprehensive payroll system reducing processing time and eliminating manual errors. Centralized employee management, automated attendance, leave requests, and digital payslip generation.', image: sipenggaji, gallery: [sipenggaji], link: 'https://si-penggaji.com/', tech: ['Django', 'Tailwind CSS', 'PostgreSQL'] },
    { title: 'Disperindagkop', subtitle: 'Information System', period: 'Sep 2024 - Present', desc: 'Data-driven system for North Kalimantan\'s Department of Industry consolidating SME data across 5 districts with analytics dashboards.', image: disperindagkop, gallery: [disperindagkop], link: 'https://disperindagkop.tiaka.web.id/', tech: ['Laravel', 'React.js', 'OpenLayers', 'ShadCN UI', 'TypeScript'] },
    { title: 'SI-Nazwa', subtitle: 'Bakery Management', period: 'Apr 2024 - Present', desc: 'Mobile-first bakery solution integrating inventory, production, delivery tracking, and POS with real-time sync.', image: sinazwa, gallery: [sinazwa], link: 'https://pia-nazwa-smd.shop/', tech: ['Next.js', 'Laravel', 'React.js', 'Tailwind CSS'] },
    { title: 'Panglima Propertindo', subtitle: 'Property Website', period: '2024', desc: 'Sharia-compliant property developer website with responsive design.', image: panglima, gallery: [panglima], link: 'https://panglimapropertindo.id/', tech: ['Next.js', 'React.js', 'Laravel', 'Tailwind CSS'] },
    { title: 'On-Journey', subtitle: 'Travel Platform', period: '2021 - 2024', desc: 'Travel platform connecting travelers with agents for Indonesian destinations.', image: onjourney, gallery: [onjourney], link: 'https://onjourney.id', tech: ['Nuxt.js', 'Django', 'Firebase', 'Tailwind CSS'] },
    { title: 'Satu Data Mahulu', subtitle: 'Open Data Platform', period: 'Feb 2023 - Present', desc: 'Unified data platform consolidating information from 12 government departments with API integrations.', image: onedata, gallery: [onedata], link: 'https://data.mahakamulukab.go.id/', tech: ['CKAN', 'Django', 'Python', 'PostgreSQL', 'Docker'] },
    { title: 'e-SINTA', subtitle: 'Data Analysis Platform', period: 'Oct 2023 - Nov 2023', desc: 'Analysis platform identifying high-risk areas for poverty interventions. Improved resource allocation by 50%.', image: esinta, gallery: [esinta], link: '#', tech: ['Laravel'] },
    { title: 'Portal Wisata Pampang', subtitle: 'Cultural Tourism', period: '2023', desc: 'Digital platform for Desa Budaya Pampang featuring event calendars and traditional ceremonies.', image: portal, gallery: [portal], link: '#', tech: ['Laravel', 'Inertia.js', 'React.js', 'TypeScript'] },
    { title: 'HBICS Website', subtitle: 'School System', period: '2022 - 2023', desc: 'Student information system for academic guidance and achievements tracking with live chat.', image: hbics, gallery: [hbics], link: 'https://highschool.hbics.sch.id/', tech: ['React.js', 'Vue.js', 'Django', 'TypeScript', 'Socket.io'] },
    { title: 'Check In/Out App', subtitle: 'Employee Tracking', period: 'Dec 2021 - Jun 2023', desc: 'Mobile solution eliminating paper-based employee tracking with Google Maps location verification.', image: onjourney, gallery: [onjourney], link: '#', tech: ['Vue Native', 'Django', 'Django REST Framework', 'Google Maps API'] },
  ];

  const certifications = [
    { name: 'MongoDB for SQL Experts', issuer: 'MongoDB', date: 'Oct 2024', id: 'MDBdnkb38ow01', link: 'https://learn.mongodb.com/c/rij3JDAdTVuTzmeeKBeuqA', photo: cert7 },
    { name: 'Belajar JavaScript Async', issuer: 'CODEPOLITAN', date: 'Jan 2024', id: 'SQIYH2L', link: 'https://codepolitan.com/c/SQIYH2L', photo: cert6 },
    { name: 'Kelas Belajar Docker untuk Pemula', issuer: 'CODEPOLITAN', date: 'Jan 2024', id: 'VZKGPK7', link: 'https://codepolitan.com/c/VZKGPK7', photo: cert5 },
    { name: 'Setting Up Server dgn Alibaba Cloud', issuer: 'CODEPOLITAN', date: 'Jan 2024', id: 'RYAPJAO', link: 'https://codepolitan.com/c/RYAPJAO', photo: cert4 },
    { name: 'UI Styleguide with Figma', issuer: 'BuildWithAngga', date: 'Jan 2024', id: '6B6sP2ZKH7', link: null, photo: cert3 },
    { name: 'AWS Technical Essentials', issuer: 'Orbit Future Academy', date: 'Sep 2023', id: 'ORBITFA6524e0556f7c0', link: 'https://erp.orbitfutureacademy.com/pub/certificate/verification/ORBITFA6524e0556f7c0', photo: cert2 },
    { name: 'Architecting on AWS', issuer: 'Orbit Future Academy', date: 'Sep 2023', id: 'ORBITFA6524f221dea0', link: 'https://erp.orbitfutureacademy.com/pub/certificate/verification/ORBITFA6524f221dea09', photo: cert1 },
  ];

  const skillCategories = [
    { name: 'Frontend Development', icon: 'fa-desktop', skills: ['React.js', 'Next.js', 'Vue.js', 'Svelte', 'Astro JS', 'TypeScript', 'TailwindCSS', 'GSAP', 'Responsive Design'] },
    { name: 'Backend Development', icon: 'fa-server', skills: ['Python', 'Django', 'Golang', 'PHP', 'Laravel', 'Firebase', 'PostgreSQL', 'MySQL', 'API Integration'] },
    { name: 'DevOps & Tools', icon: 'fa-cogs', skills: ['Git', 'Docker', 'Nginx', 'Ubuntu', 'Agile/Scrum'] },
    { name: 'IT Infrastructure & Hotel Systems', icon: 'fa-network-wired', skills: ['MikroTik', 'Ruijie', 'PABX System', 'IT Support & Smart Door Lock', 'IT Hardware & Device Maintenance'] },
  ];
</script>

<svelte:head>
  <title>Ricko Tiaka | Full-Stack Developer & IT Supervisor</title>
  <meta name="description" content="Portfolio of Ricko Caesar Aprilla Tiaka â€” Full-Stack Developer, IT Supervisor, and Founder of NgomonginIT. Building fast, scalable web products and digital solutions." />
</svelte:head>

<!-- Hero -->
<section id="about" class="relative overflow-hidden bg-gradient-to-b from-gray-50 to-white" bind:this={heroRef}>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-20">
    <div class="flex flex-col lg:flex-row items-start gap-10 lg:gap-16">
      <div class="w-full lg:w-80 flex-shrink-0 mx-auto lg:mx-0">
        <div class="relative group">
          <div class="absolute -inset-1 bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 rounded-2xl blur-xl opacity-50 group-hover:opacity-75 transition-opacity duration-500"></div>
          <img src={logo} alt="Ricko Tiaka" class="relative rounded-2xl w-full h-auto transform group-hover:scale-[1.02] transition-transform duration-700" loading="eager" />
        </div>
      </div>

      <div class="flex-1 text-center lg:text-left">
        <p class="text-indigo-600 font-semibold tracking-widest uppercase text-xs mb-3">IT Supervisor Â· Full-Stack Developer Â· Founder</p>
        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-gray-900 mb-4 tracking-tight leading-tight">
          Hi, I'm <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-600 via-purple-500 to-pink-500">Ricko Tiaka</span>
        </h1>

        <div class="flex flex-wrap justify-center lg:justify-start gap-x-5 gap-y-2 text-sm text-gray-500 mb-6">
          <span class="inline-flex items-center gap-2"><i class="fas fa-envelope text-indigo-400 w-4"></i>bussiness.needs.rctka@gmail.com</span>
          <span class="inline-flex items-center gap-2"><i class="fas fa-globe text-indigo-400 w-4"></i>itsmericko.vercel.app</span>
          <span class="inline-flex items-center gap-2"><i class="fab fa-linkedin text-indigo-400 w-4"></i>linkedin.com/in/ricko-caesar-aprilla-tiaka</span>
          <span class="inline-flex items-center gap-2"><i class="fas fa-map-marker-alt text-indigo-400 w-4"></i>Samarinda, Indonesia</span>
        </div>

        <p class="text-base text-gray-600 leading-relaxed mb-6 max-w-3xl mx-auto lg:mx-0">
          Results-driven Full-Stack Developer with 6+ years of experience building fast, reliable web products and enterprise systems. Currently serving as Information Technology Supervisor at Golden Season Hotel and Founder of NgomonginIT, combining hands-on engineering with IT operations and tech education.
        </p>

        <div class="flex flex-wrap justify-center lg:justify-start gap-2 mb-8">
          <span class="px-3 py-1.5 text-xs font-medium rounded-full bg-indigo-50 text-indigo-700 border border-indigo-100">6+ Years Experience</span>
          <span class="px-3 py-1.5 text-xs font-medium rounded-full bg-emerald-50 text-emerald-700 border border-emerald-100">20+ Projects Delivered</span>
          <span class="px-3 py-1.5 text-xs font-medium rounded-full bg-amber-50 text-amber-700 border border-amber-100">4,000+ Readers</span>
        </div>

        <div class="flex flex-wrap justify-center lg:justify-start gap-3">
          <a href="#projects" class="group inline-flex items-center gap-2 bg-gradient-to-r from-indigo-600 to-purple-600 text-white px-6 py-3 rounded-full font-medium hover:from-indigo-700 hover:to-purple-700 transition-all duration-300 shadow-lg shadow-indigo-200 hover:shadow-xl">
            View Projects <i class="fas fa-arrow-right text-sm transition-transform group-hover:translate-x-1"></i>
          </a>
          <a href="#experience" class="inline-flex items-center gap-2 bg-white text-gray-700 px-6 py-3 rounded-full font-medium border border-gray-200 hover:border-indigo-200 hover:text-indigo-600 hover:bg-indigo-50 transition-all duration-300 shadow-sm">
            Experience <i class="fas fa-briefcase text-sm"></i>
          </a>
        </div>
</div>
  </div>
</section>

<SupportButton />

<!-- Experience -->
<section id="experience" class="py-16 lg:py-24 bg-gray-50">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <p class="text-indigo-600 font-semibold tracking-widest uppercase text-xs mb-3">Professional Experience</p>
      <h2 class="text-4xl sm:text-5xl font-bold text-gray-900">Career Path</h2>
      <p class="text-gray-500 mt-3 max-w-xl mx-auto">6+ years of delivering impact across industries</p>
    </div>

    <div class="max-w-4xl mx-auto space-y-6" bind:this={expRef}>
      {#each experiences as group, gi}
        {@const color = accentColors[gi % accentColors.length]}
        <div class="gsap-card group relative bg-white rounded-2xl shadow-lg hover:shadow-2xl transition-all duration-500 border border-gray-100 hover:-translate-y-1 overflow-hidden">
          <div class="absolute left-0 top-0 bottom-0 w-1.5 bg-gradient-to-b {color}"></div>
          <div class="p-6 lg:p-8">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-5">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br {color} flex items-center justify-center text-white text-sm shadow-md shrink-0">
                  <i class="fas fa-building"></i>
                </div>
                <h3 class="text-xl font-bold text-gray-900 group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r {color} transition-all duration-300">{group.company}</h3>
              </div>
              {#if group.location}
                <span class="text-xs text-gray-400 flex items-center gap-1.5"><i class="fas fa-map-marker-alt"></i>{group.location}</span>
              {/if}
            </div>

            <div class="space-y-4">
              {#each group.roles as role, ri}
                <div class="pl-4 border-l-2 border-gray-200">
                  <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1 mb-2">
                    <h4 class="text-base font-semibold text-gray-800">{role.title}</h4>
                    <span class="shrink-0 text-xs font-medium text-gray-500 bg-gray-100 px-3 py-1 rounded-full">{role.period}</span>
                  </div>
                  <ul class="space-y-1.5">
                    {#each role.highlights as point}
                      <li class="text-sm text-gray-600 leading-relaxed flex items-start gap-2">
                        <i class="fas fa-circle text-[4px] text-indigo-400 mt-1.5 shrink-0"></i>
                        <span>{point}</span>
                      </li>
                    {/each}
                  </ul>
                </div>
              {/each}
            </div>

            {#if group.tools?.length}
              <div class="mt-5 pt-4 border-t border-gray-100">
                <p class="text-[11px] font-semibold tracking-widest uppercase text-gray-400 mb-2">Tools &amp; Skills</p>
                <div class="flex flex-wrap gap-1.5">
                  {#each group.tools as tool}
                    <span class="px-2.5 py-1 text-[11px] font-medium rounded-md bg-gray-50 text-gray-600 border border-gray-200">{tool}</span>
                  {/each}
                </div>
              </div>
            {/if}
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- Skills -->
<section id="skills" class="py-16 lg:py-24 bg-white">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <p class="text-indigo-600 font-semibold tracking-widest uppercase text-xs mb-3">Expertise</p>
      <h2 class="text-4xl sm:text-5xl font-bold text-gray-900">Technical Skills</h2>
      <p class="text-gray-500 mt-3 max-w-xl mx-auto">Core competencies across the full development stack</p>
    </div>

    <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto" bind:this={skillRef}>
      {#each skillCategories as cat, i}
        {@const color = accentColors[i]}
        <div class="gsap-card group relative bg-gradient-to-br from-gray-50 to-white rounded-2xl p-8 shadow-lg hover:shadow-2xl transition-all duration-500 border border-gray-100 hover:-translate-y-2 overflow-hidden">
          <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-br {color} opacity-[0.04] rounded-bl-[4rem] transition-all duration-500 group-hover:opacity-[0.08] group-hover:scale-150"></div>
          <div class="relative z-10">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br {color} flex items-center justify-center text-white text-xl shadow-lg mb-6 group-hover:scale-110 group-hover:rotate-3 transition-all duration-500">
              <i class="fas {cat.icon}"></i>
            </div>
            <h3 class="text-lg font-bold text-gray-900 mb-4 group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r {color} transition-all duration-300">{cat.name}</h3>
            <div class="flex flex-wrap gap-2">
              {#each cat.skills as skill}
                <span class="px-3 py-1.5 text-xs font-medium rounded-lg bg-gray-100 text-gray-600
                  group-hover:bg-gradient-to-r group-hover:text-white transition-all duration-300
                  {color.startsWith('from-indigo') && 'group-hover:from-indigo-500 group-hover:to-purple-500'}
                  {color.startsWith('from-emerald') && 'group-hover:from-emerald-500 group-hover:to-teal-500'}
                  {color.startsWith('from-blue') && 'group-hover:from-blue-500 group-hover:to-cyan-500'}
                  {color.startsWith('from-orange') && 'group-hover:from-orange-500 group-hover:to-amber-500'}
                  {color.startsWith('from-rose') && 'group-hover:from-rose-500 group-hover:to-pink-500'}
                  {color.startsWith('from-violet') && 'group-hover:from-violet-500 group-hover:to-purple-500'}
                  {color.startsWith('from-sky') && 'group-hover:from-sky-500 group-hover:to-indigo-500'}">{skill}</span>
              {/each}
            </div>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- Education -->
<section id="education" class="py-16 lg:py-24 bg-gray-50">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <p class="text-indigo-600 font-semibold tracking-widest uppercase text-xs mb-3">Academic Background</p>
      <h2 class="text-4xl sm:text-5xl font-bold text-gray-900">Education</h2>
      <p class="text-gray-500 mt-3 max-w-xl mx-auto">Foundation that shaped my technical expertise</p>
    </div>

    <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto" bind:this={eduRef}>
      {#each education as edu, i}
        <div class="gsap-card group relative bg-gradient-to-br from-gray-50 to-white rounded-3xl p-8 shadow-lg hover:shadow-2xl transition-all duration-500 border border-gray-100 hover:-translate-y-2 overflow-hidden">
          <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-br from-indigo-100/50 to-purple-100/50 rounded-bl-[4rem] transition-all duration-500 group-hover:scale-150"></div>
          <div class="relative z-10">
            <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center text-white text-xl shadow-lg mb-6 group-hover:scale-110 group-hover:rotate-3 transition-all duration-500">
              <i class="fas {edu.icon}"></i>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-1 group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r group-hover:from-indigo-600 group-hover:to-purple-600 transition-all duration-300">{edu.school}</h3>
            <p class="text-indigo-600 font-medium text-sm mb-4">{edu.degree}</p>
            <div class="flex items-center gap-2 text-sm text-gray-500"><i class="far fa-calendar-alt text-indigo-400"></i><span>{edu.period}</span></div>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- Projects -->
<section id="projects" class="py-16 lg:py-24 bg-white">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <p class="text-indigo-600 font-semibold tracking-widest uppercase text-xs mb-3">Portfolio</p>
      <h2 class="text-4xl sm:text-5xl font-bold text-gray-900">Projects</h2>
      <p class="text-gray-500 mt-3 max-w-xl mx-auto">Real-world applications built from the ground up</p>
    </div>

    <ProjectGallery bind:this={galleryComp} />

    <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8" bind:this={projectRef}>
      {#each portfolio as item, i}
        {@const color = accentColors[i % accentColors.length]}
        <div class="gsap-card group relative bg-white rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-500 hover:-translate-y-2">
          <!-- svelte-ignore a11y-click-events-have-key-events a11y-no-static-element-interactions -->
          <div class="relative h-48 overflow-hidden bg-gray-100 cursor-pointer" on:click={() => galleryComp.open(item.gallery, 0, item.title)} role="button" tabindex="0" on:keydown={(e) => e.key === 'Enter' && galleryComp.open(item.gallery, 0, item.title)}>
            {#if item.image}
              <img src={item.image} alt={item.title} class="w-full h-full object-cover transform group-hover:scale-110 transition-transform duration-700" loading="lazy" decoding="async" />
            {:else}
              <div class="w-full h-full bg-gradient-to-br {color} flex items-center justify-center">
                <span class="text-5xl font-bold text-white/80">{item.title.charAt(0)}</span>
              </div>
            {/if}
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-black/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            <div class="absolute top-3 left-3"><span class="text-xs font-medium bg-white/90 backdrop-blur-sm text-gray-700 px-2.5 py-1 rounded-full shadow-sm">{item.period}</span></div>
            <div class="absolute bottom-3 left-3 opacity-0 group-hover:opacity-100 transition-all duration-500 translate-y-2 group-hover:translate-y-0">
              <a href={item.link} target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 bg-white/90 backdrop-blur-sm text-gray-900 px-3 py-1.5 rounded-full text-xs font-medium hover:bg-white transition-colors shadow-lg" on:click|stopPropagation><i class="fas fa-external-link-alt"></i> Live Demo</a>
            </div>
          </div>
          <div class="relative p-6">
            <div class="absolute top-0 left-6 right-6 h-0.5 bg-gradient-to-r {color} scale-x-0 group-hover:scale-x-100 transition-transform duration-500 origin-left"></div>
            <p class="text-xs font-medium text-indigo-600 mb-1">{item.subtitle}</p>
            <h3 class="text-lg font-bold text-gray-900 mb-2 group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r {color} transition-all duration-300">{item.title}</h3>
            <p class="text-sm text-gray-600 leading-relaxed line-clamp-3 mb-4">{item.desc}</p>
            <div class="flex flex-wrap gap-1.5 mb-4">
              {#each item.tech as tech}
                <span class="px-2.5 py-1 text-xs font-medium rounded-lg bg-gray-100 text-gray-600 group-hover:bg-gradient-to-r {color} group-hover:text-white transition-all duration-300">{tech}</span>
              {/each}
            </div>
            <a href={item.link} target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-medium text-indigo-600 hover:text-indigo-800 transition-all duration-300 group/link">
              <span>View Project</span> <i class="fas fa-arrow-right text-xs transition-all duration-300 group-hover/link:translate-x-1"></i>
            </a>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<!-- Certifications -->
<section id="certifications" class="py-16 lg:py-24 bg-gray-50">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <p class="text-indigo-600 font-semibold tracking-widest uppercase text-xs mb-3">Credentials</p>
      <h2 class="text-4xl sm:text-5xl font-bold text-gray-900">Certifications</h2>
      <p class="text-gray-500 mt-3 max-w-xl mx-auto">Industry-recognized certifications that validate my expertise</p>
    </div>

    <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8" bind:this={certRef}>
      {#each certifications as cert, i}
        {@const color = accentColors[i % accentColors.length]}
        <PopUpImage imageSrc={cert.photo} altText={cert.name}>
          <div class="gsap-card group relative bg-gradient-to-br from-gray-50 to-white rounded-2xl p-6 shadow-md hover:shadow-2xl transition-all duration-500 border border-gray-100 hover:-translate-y-2 h-full cursor-pointer overflow-hidden">
            <div class="absolute top-0 right-0 w-24 h-24 bg-gradient-to-br {color} opacity-5 rounded-bl-[3rem] transition-all duration-500 group-hover:opacity-10 group-hover:scale-150"></div>
            <div class="relative z-10">
              <div class="flex items-start justify-between mb-4">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br {color} flex items-center justify-center text-white shadow-md group-hover:scale-110 group-hover:rotate-6 transition-all duration-500"><i class="fas fa-certificate text-sm"></i></div>
                <span class="text-xs font-medium text-gray-400 bg-gray-100 px-2.5 py-1 rounded-full whitespace-nowrap">{cert.date}</span>
              </div>
              <h3 class="text-base font-bold text-gray-900 mb-1.5 leading-snug group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r {color} transition-all duration-300">{cert.name}</h3>
              <p class="text-sm text-indigo-600 font-medium mb-3">{cert.issuer}</p>
              <div class="flex items-center gap-1.5 text-xs text-gray-400 bg-gray-50 rounded-lg px-3 py-2 mb-4"><i class="fas fa-fingerprint text-indigo-300"></i><span class="truncate">{cert.id}</span></div>
              {#if cert.link}
                <a href={cert.link} target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-sm font-medium text-indigo-600 hover:text-indigo-800 transition-all duration-300 group/link" on:click|stopPropagation><i class="fas fa-shield-alt text-xs"></i><span>Verify</span><i class="fas fa-external-link-alt text-xs transition-transform group-hover/link:translate-x-0.5"></i></a>
              {:else}
                <span class="inline-flex items-center gap-1.5 text-sm text-gray-400"><i class="fas fa-shield-alt text-xs"></i><span>Credential</span></span>
              {/if}
            </div>
          </div>
        </PopUpImage>
      {/each}
    </div>
  </div>
</section>
