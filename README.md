<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agri Rental App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        border: 'hsl(var(--border))',
                        input: 'hsl(var(--input))',
                        ring: 'hsl(var(--ring))',
                        background: 'hsl(var(--background))',
                        foreground: 'hsl(var(--foreground))',
                        primary: {
                            DEFAULT: 'hsl(var(--primary))',
                            foreground: 'hsl(var(--primary-foreground))',
                        },
                        secondary: {
                            DEFAULT: 'hsl(var(--secondary))',
                            foreground: 'hsl(var(--secondary-foreground))',
                        },
                        muted: {
                            DEFAULT: 'hsl(var(--muted))',
                            foreground: 'hsl(var(--muted-foreground))',
                        },
                        accent: {
                            DEFAULT: 'hsl(var(--accent))',
                            foreground: 'hsl(var(--accent-foreground))',
                        },
                        popover: {
                            DEFAULT: 'hsl(var(--popover))',
                            foreground: 'hsl(var(--popover-foreground))',
                        },
                        card: {
                            DEFAULT: 'hsl(var(--card))',
                            foreground: 'hsl(var(--card-foreground))',
                        },
                    },
                    borderRadius: {
                        'xl': 'calc(var(--radius) + 4px)',
                        '2xl': 'calc(var(--radius) + 8px)',
                        '3xl': 'calc(var(--radius) + 12px)',
                    },
                },
            },
        };
    </script>
    <style>
        :root {
            --background: 0 0% 100%;
            --foreground: 222.2 84% 4.9%;
            --card: 0 0% 100%;
            --card-foreground: 222.2 84% 4.9%;
            --popover: 0 0% 100%;
            --popover-foreground: 222.2 84% 4.9%;
            --primary: 222.2 47.4% 11.2%;
            --primary-foreground: 210 40% 98%;
            --secondary: 210 40% 96.1%;
            --secondary-foreground: 222.2 47.4% 11.2%;
            --muted: 210 40% 96.1%;
            --muted-foreground: 215.4 16.3% 46.9%;
            --accent: 210 40% 96.1%;
            --accent-foreground: 222.2 47.4% 11.2%;
            --destructive: 0 84.2% 60.2%;
            --destructive-foreground: 210 40% 98%;
            --border: 214.3 31.8% 91.4%;
            --input: 214.3 31.8% 91.4%;
            --ring: 222.2 84% 4.9%;
            --radius: 0.5rem;
        }

        .dark {
            --background: 222.2 84% 4.9%;
            --foreground: 210 40% 98%;
            --card: 222.2 84% 4.9%;
            --card-foreground: 210 40% 98%;
            --popover: 222.2 84% 4.9%;
            --popover-foreground: 210 40% 98%;
            --primary: 210 40% 98%;
            --primary-foreground: 222.2 47.4% 11.2%;
            --secondary: 217.2 32.6% 17.5%;
            --secondary-foreground: 210 40% 98%;
            --muted: 217.2 32.6% 17.5%;
            --muted-foreground: 215 20.2% 65.1%;
            --accent: 217.2 32.6% 17.5%;
            --accent-foreground: 210 40% 98%;
            --destructive: 0 62.8% 30.6%;
            --destructive-foreground: 210 40% 98%;
            --border: 217.2 32.6% 17.5%;
            --input: 217.2 32.6% 17.5%;
            --ring: 212.7 26.8% 83.9%;
        }

        body {
            font-family: 'Inter', sans-serif;
        }
        .icon {
            display: inline-block;
            vertical-align: middle;
        }
        .feather {
            width: 1rem;
            height: 1rem;
            stroke-width: 2;
        }
        .modal {
            transition: opacity 0.3s ease, transform 0.3s ease;
        }
    </style>
</head>
<body class="bg-background text-foreground">
    <!-- Main App Container -->
    <div id="app"></div>
    
    <!-- Feather Icons -->
    <script src="https://unpkg.com/feather-icons"></script>
    <script>
        feather.replace();
    </script>
    
    <script>
        // Gemini API Configuration
        const apiKey = ""; // Canvas will provide API key at runtime
        const geminiApiUrl = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=" + apiKey;

        // -------------------- UI Helpers --------------------
        function createEl(tag, classes = [], content = '') {
            const el = document.createElement(tag);
            if (classes.length) el.className = classes.join(' ');
            el.innerHTML = content;
            return el;
        }

        function createButton(text, classes = [], onClick, icon) {
            const btn = createEl('button', classes.concat(['rounded-2xl', 'transition-colors', 'focus:outline-none', 'focus:ring-2', 'focus:ring-ring']));
            if (icon) {
                btn.innerHTML = `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather icon h-4 w-4 mr-2">${icon}</svg><span>${text}</span>`;
            } else {
                btn.textContent = text;
            }
            btn.onclick = onClick;
            return btn;
        }
        
        function getIcon(name, classes = []) {
            const icons = {
                'search': '<path d="M11 11a7 7 0 1 0 0 14a7 7 1 0 0 0 0 -14z"/><path d="M21 21l-4.35-4.35"/>',
                'tractor': '<path d="M12 18v-4h-4v4a2 2 0 0 0 2 2h8a2 2 0 0 0 2 -2v-4h-4v4"/> <path d="M4 10v6a2 2 0 0 0 2 2h10a2 2 0 0 0 2 -2v-6l-2 -2h-8z"/> <path d="M12 2v2"/> <path d="M16 2v2"/> <path d="M8 2v2"/>',
                'plus-circle': '<circle cx="12" cy="12" r="10"/><path d="M12 8v8"/><path d="M8 12h8"/>',
                'log-out': '<path d="M9 21H5a2 2 0 0 1 -2 -2V5a2 2 0 0 1 2 -2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/>',
                'chevron-right': '<polyline points="9 18 15 12 9 6"/>',
                'chevron-left': '<polyline points="15 18 9 12 15 6"/>',
                'calendar': '<rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>',
                'clock': '<circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>',
                'map-pin': '<path d="M12 2c-3.87 0-7 3.13-7 7a7 7 0 0 0 7 7c3.87 0 7-3.13 7-7a7 7 0 0 0 -7 -7z"/><circle cx="12" cy="12" r="3"/>',
                'indian-rupee': '<path d="M8 2a2 2 0 0 1 2 2v10a2 2 0 0 1 -2 2h-1a2 2 0 0 1 -2 -2v-10a2 2 0 0 1 2 -2h1z"/><line x1="7" y1="21" x2="17" y2="21"/><line x1="12" y1="21" x2="12" y2="18"/>',
                'credit-card': '<rect x="1" y="4" width="22" height="16" rx="2"/><path d="M1 10h22"/><path d="M1 15h22"/>',
                'smartphone': '<rect x="5" y="2" width="14" height="20" rx="2" ry="2"/><line x1="12" y1="18" x2="12" y2="18"/>',
                'user': '<circle cx="12" cy="7" r="4"/><path d="M12 14c-4.42 0 -8 3.58 -8 8h16c0 -4.42 -3.58 -8 -8 -8z"/>',
                'star': '<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>',
                'filter': '<polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3"/>',
                'camera': '<path d="M23 19a2 2 0 0 1 -2 2H3a2 2 0 0 1 -2 -2V8a2 2 0 0 1 2 -2h3l2-3h6l2 3h3a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/>',
                'upload': '<path d="M21 15v4a2 2 0 0 1 -2 2H5a2 2 0 0 1 -2 -2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/>',
                'x': '<line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>',
                'check-circle': '<path d="M22 11.08V12a10 10 0 1 1 -5.93 -8.84"/><polyline points="22 4 12 14.01 9 11.01"/>'
            };
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="h-4 w-4 ${classes.join(' ')}">${icons[name] || ''}</svg>`;
            return svg;
        }

        function toggleModal(show, title = '', content = '') {
            const modal = document.getElementById('modal');
            if (show) {
                document.getElementById('modal-title').textContent = title;
                document.getElementById('modal-content').innerHTML = content;
                modal.classList.remove('opacity-0', 'scale-95', 'pointer-events-none');
                modal.classList.add('opacity-100', 'scale-100');
            } else {
                modal.classList.remove('opacity-100', 'scale-100');
                modal.classList.add('opacity-0', 'scale-95', 'pointer-events-none');
            }
        }

        // -------------------- State and Data --------------------
        let user = null;
        let view = "login";
        let query = "";
        let category = "All";
        let filter = "recent";
        let listings = [];
        let bookings = [];
        let selectedListing = null;

        const uid = () => Math.random().toString(36).slice(2, 9);
        const todayISO = () => new Date().toISOString().slice(0, 10);
        
        const INITIAL_LISTINGS = [
            { id: uid(), title: "Mahindra 575 DI Tractor", category: "Tractor", location: "Nagpur, MH", rateType: "day", rate: 3500, photo: "https://images.unsplash.com/photo-1600703136490-4cb4df2813fc?q=80&w=1200&auto=format&fit=crop", description: "Reliable 2WD tractor ideal for ploughing and haulage.", owner: { id: "owner-1", name: "Rakesh Sharma", phone: "+91 90000 11111", rating: 4.6 }, createdAt: Date.now() - 1000 * 60 * 60 * 24 * 2 },
            { id: uid(), title: "Rotavator 6ft", category: "Cultivator", location: "Akola, MH", rateType: "hour", rate: 500, photo: "https://images.unsplash.com/photo-1590165482129-7d4aaf76e0d0?q=80&w=1200&auto=format&fit=crop", description: "Heavy-duty rotavator, maintained and sharp blades.", owner: { id: "owner-2", name: "Pooja Patil", phone: "+91 92222 33333", rating: 4.8 }, createdAt: Date.now() - 1000 * 60 * 60 * 12 },
            { id: uid(), title: "Harvester Combine", category: "Harvester", location: "Nanded, MH", rateType: "day", rate: 12000, photo: "https://images.unsplash.com/photo-1516632664305-eda5d6a0a1f0?q=80&w=1200&auto=format&fit=crop", description: "High output combine, operator available on request.", owner: { id: "owner-3", name: "Sanjay Kale", phone: "+91 95555 77777", rating: 4.4 }, createdAt: Date.now() - 1000 * 60 * 60 * 24 * 30 },
        ];
        const CATEGORIES = ["Tractor", "Cultivator", "Harvester", "Seeder", "Sprayer", "Trolley", "Plough"];

        const loadData = () => {
            user = JSON.parse(localStorage.getItem('agrirental:user'));
            listings = JSON.parse(localStorage.getItem('agrirental:listings')) || INITIAL_LISTINGS;
            bookings = JSON.parse(localStorage.getItem('agrirental:bookings')) || [];
            view = user ? "home" : "login";
        };

        const saveData = () => {
            localStorage.setItem('agrirental:user', JSON.stringify(user));
            localStorage.setItem('agrirental:listings', JSON.stringify(listings));
            localStorage.setItem('agrirental:bookings', JSON.stringify(bookings));
        };
        
        let toastTimeout = null;
        const showToast = (msg) => {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('hidden', 'opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('opacity-0');
                setTimeout(() => toast.classList.add('hidden'), 300);
            }, 2200);
        };
        
        // -------------------- Rendering Functions --------------------
        const renderApp = () => {
            const app = document.getElementById('app');
            app.innerHTML = '';
            
            // Render TopBar
            app.appendChild(renderTopBar());

            // Render Main Content
            const main = createEl('main', ['py-6']);
            if (view === "login") {
                main.appendChild(renderLogin());
            } else if (view === "home") {
                main.appendChild(renderHome());
            } else if (view === "details") {
                main.appendChild(renderDetails());
            } else if (view === "profile") {
                main.appendChild(renderProfile());
            } else if (view === "payment") {
                main.appendChild(renderPayment());
            }
            app.appendChild(main);
            
            // Add Modal and Toast containers
            app.appendChild(renderModal());
            app.appendChild(renderToast());
        };

        const renderTopBar = () => {
            const bar = createEl('div', ['sticky', 'top-0', 'z-10', 'bg-background/80', 'backdrop-blur', 'border-b']);
            const container = createEl('div', ['max-w-5xl', 'mx-auto', 'px-4', 'py-3', 'flex', 'items-center', 'justify-between']);
            const homeBtn = createEl('button', ['flex', 'items-center', 'gap-2', 'font-semibold']);
            homeBtn.innerHTML = `${getIcon('tractor')} Agri Rental`;
            homeBtn.onclick = () => { view = 'home'; renderApp(); };

            const right = createEl('div', ['flex', 'items-center', 'gap-2']);
            const listBtn = createButton('List Equipment', ['bg-muted', 'text-muted-foreground', 'border', 'border-input', 'px-4', 'py-2'], () => {
                toggleModal(true, 'List Equipment', renderListEquipmentForm().outerHTML);
                document.getElementById('list-form').onsubmit = (e) => {
                    e.preventDefault();
                    addListing(new FormData(e.target));
                };
            }, 'plus-circle');
            
            const profileBtn = createButton('Profile', ['bg-muted', 'text-muted-foreground', 'border', 'border-input', 'px-4', 'py-2'], () => { view = 'profile'; renderApp(); }, 'user');
            
            const logoutBtn = createButton('Logout', ['bg-destructive', 'text-destructive-foreground', 'px-4', 'py-2'], () => {
                user = null;
                saveData();
                view = 'login';
                showToast('Logged out');
                renderApp();
            }, 'log-out');
            
            right.appendChild(listBtn);
            right.appendChild(profileBtn);
            if(user) right.appendChild(logoutBtn);
            
            container.appendChild(homeBtn);
            container.appendChild(right);
            bar.appendChild(container);
            return bar;
        };
        
        const renderLogin = () => {
            const container = createEl('div', ['max-w-md', 'mx-auto', 'px-4']);
            const card = createEl('div', ['bg-card', 'text-card-foreground', 'rounded-2xl', 'shadow-sm', 'border', 'overflow-hidden']);
            const content = createEl('div', ['p-6']);
            content.innerHTML = `
                <h1 class="text-2xl font-semibold mb-1">Welcome</h1>
                <p class="text-sm text-muted-foreground mb-6">Login or create an account to rent or list equipment.</p>
                <form id="login-form" class="grid gap-3">
                    <label class="text-sm font-medium">Phone</label>
                    <input name="phone" type="tel" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50" placeholder="e.g. +91 90000 00000" />
                    <label class="text-sm font-medium">Name</label>
                    <input name="name" type="text" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50" placeholder="Your name" />
                    <label class="text-sm font-medium">Password</label>
                    <input name="pwd" type="password" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50" placeholder="••••••••" />
                    <button type="submit" class="inline-flex items-center justify-center whitespace-nowrap rounded-2xl text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-primary text-primary-foreground hover:bg-primary/90 h-10 px-4 py-2 mt-2">Continue</button>
                </form>
                <div class="flex items-center gap-2 mt-4 text-xs text-muted-foreground">
                    <span>By continuing you agree to our</span>
                    <a class="underline" href="#">Terms</a>
                    <span>&</span>
                    <a class="underline" href="#">Privacy</a>
                </div>
            `;
            card.appendChild(content);
            container.appendChild(card);
            
            setTimeout(() => {
                document.getElementById('login-form').onsubmit = (e) => {
                    e.preventDefault();
                    const form = new FormData(e.target);
                    user = { id: uid(), name: form.get('name') || "Guest", phone: form.get('phone') };
                    saveData();
                    view = "home";
                    showToast('Logged in');
                    renderApp();
                };
            }, 0);

            return container;
        };

        const renderHome = () => {
            const container = createEl('div', ['space-y-6']);
            const searchBar = createEl('div', ['max-w-5xl', 'mx-auto', 'px-4']);
            searchBar.innerHTML = `
                <div class="flex gap-2">
                    <div class="flex-1 relative">
                        ${getIcon('search', ['absolute', 'left-3', 'top-1/2', '-translate-y-1/2', 'text-muted-foreground'])}
                        <input id="search-input" type="text" class="flex h-10 w-full rounded-md border border-input bg-background px-3 pl-9 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2" placeholder="Search tractors, cultivators, locations…">
                    </div>
                    <select id="category-select" class="flex h-10 w-[160px] rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2">
                        <option value="All">All</option>
                        ${CATEGORIES.map(c => `<option value="${c}">${c}</option>`).join('')}
                    </select>
                    <select id="filter-select" class="flex h-10 w-[140px] rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2">
                        <option value="recent">Recent</option>
                        <option value="today">Today</option>
                        <option value="year">This Year</option>
                    </select>
                </div>
            `;
            container.appendChild(searchBar);

            const section = createEl('div', ['w-full', 'max-w-5xl', 'mx-auto', 'px-4']);
            section.innerHTML = `
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-xl font-semibold tracking-tight">Browse Equipment</h2>
                    <span class="inline-flex items-center px-3 py-1 rounded-full text-xs bg-muted border">
                        ${getIcon('filter', ['mr-1'])} <span id="results-count">0 results</span>
                    </span>
                </div>
                <div id="listings-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
            `;
            container.appendChild(section);

            const renderListings = () => {
                const grid = document.getElementById('listings-grid');
                if (!grid) return;
                
                const filteredListings = filterListings();
                document.getElementById('results-count').textContent = `${filteredListings.length} results`;
                grid.innerHTML = '';

                if (filteredListings.length === 0) {
                    grid.innerHTML = `<div class="col-span-full text-center text-sm text-muted-foreground p-8 border rounded-2xl">No items match your search. Try changing filters.</div>`;
                    return;
                }

                filteredListings.forEach(item => {
                    const card = createEl('div', ['bg-card', 'text-card-foreground', 'rounded-2xl', 'overflow-hidden', 'border', 'hover:shadow-md', 'transition']);
                    card.innerHTML = `
                        <div class="aspect-[16/10] bg-muted" style="background-image: url('${item.photo}'); background-size: cover; background-position: center;"></div>
                        <div class="p-4 space-y-2">
                            <div class="flex items-start justify-between gap-4">
                                <div>
                                    <h3 class="font-medium leading-tight">${item.title}</h3>
                                    <div class="text-xs text-muted-foreground mt-1">${item.location} • ${item.category}</div>
                                </div>
                                <div class="text-right">
                                    <div class="font-semibold inline-flex items-center">${getIcon('indian-rupee', ['h-4', 'w-4'])}<span>${item.rate}</span><span class="text-xs text-muted-foreground">/${item.rateType}</span></div>
                                </div>
                            </div>
                            <div class="flex items-center justify-between text-xs text-muted-foreground">
                                <div class="inline-flex items-center gap-1">${getIcon('star', ['h-3', 'w-3'])} ${item.owner.rating}</div>
                                <button class="inline-flex items-center justify-center whitespace-nowrap rounded-xl text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-primary text-primary-foreground hover:bg-primary/90 h-8 px-3 py-2">
                                    View ${getIcon('chevron-right', ['h-4', 'w-4', 'ml-1'])}
                                </button>
                            </div>
                        </div>
                    `;
                    card.querySelector('button').onclick = () => {
                        selectedListing = item;
                        view = "details";
                        renderApp();
                    };
                    grid.appendChild(card);
                });
            };

            const filterListings = () => {
                let data = [...listings];
                if (query.trim()) {
                    const q = query.toLowerCase();
                    data = data.filter(x => x.title.toLowerCase().includes(q) || x.location.toLowerCase().includes(q) || x.category.toLowerCase().includes(q));
                }
                if (category !== "All") data = data.filter(x => x.category === category);

                const now = Date.now();
                if (filter === "today") {
                    const start = new Date();
                    start.setHours(0, 0, 0, 0);
                    data = data.filter(x => x.createdAt >= start.getTime());
                } else if (filter === "year") {
                    const yearStart = new Date(new Date().getFullYear(), 0, 1).getTime();
                    data = data.filter(x => x.createdAt >= yearStart);
                }
                return data.sort((a, b) => b.createdAt - a.createdAt);
            };

            setTimeout(() => {
                document.getElementById('search-input').value = query;
                document.getElementById('category-select').value = category;
                document.getElementById('filter-select').value = filter;

                document.getElementById('search-input').oninput = (e) => {
                    query = e.target.value;
                    renderListings();
                };
                document.getElementById('category-select').onchange = (e) => {
                    category = e.target.value;
                    renderListings();
                };
                document.getElementById('filter-select').onchange = (e) => {
                    filter = e.target.value;
                    renderListings();
                };
                renderListings();
            }, 0);

            return container;
        };

        const renderDetails = () => {
            const item = selectedListing;
            if (!item) { view = 'home'; renderApp(); return; }

            const container = createEl('div', ['max-w-5xl', 'mx-auto', 'px-4']);
            const backBtn = createEl('button', ['flex', 'items-center', 'gap-1', 'text-sm', 'text-muted-foreground', 'mb-4', 'hover:underline']);
            backBtn.innerHTML = `${getIcon('chevron-left', ['h-4', 'w-4'])} Back`;
            backBtn.onclick = () => { view = "home"; renderApp(); };

            const grid = createEl('div', ['grid', 'md:grid-cols-2', 'gap-6']);
            grid.innerHTML = `
                <div class="bg-card text-card-foreground rounded-2xl border overflow-hidden">
                    <div class="aspect-[16/10] bg-muted" style="background-image: url('${item.photo}'); background-size: cover; background-position: center;"></div>
                    <div class="p-5 space-y-3">
                        <h1 class="text-xl font-semibold">${item.title}</h1>
                        <div class="flex items-center gap-3 text-sm text-muted-foreground">
                            <span class="inline-flex items-center px-3 py-1 rounded-full text-xs bg-muted border">${item.category}</span>
                            <div class="inline-flex items-center gap-1">${getIcon('map-pin', ['h-4', 'w-4'])} ${item.location}</div>
                            <div class="inline-flex items-center gap-1">${getIcon('star', ['h-4', 'w-4'])} ${item.owner.rating}</div>
                        </div>
                        <p class="text-sm">${item.description}</p>
                        <div class="text-sm text-muted-foreground">Owner: ${item.owner.name} • ${item.owner.phone}</div>
                    </div>
                </div>

                <div class="bg-card text-card-foreground rounded-2xl border">
                    <div id="booking-form" class="p-5 space-y-4">
                        <h2 class="font-semibold">Book Equipment</h2>
                        <div class="grid gap-3">
                            <label class="text-sm font-medium">Date</label>
                            <input id="booking-date" type="date" value="${todayISO()}" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                            <label class="text-sm font-medium">Time</label>
                            <input id="booking-time" type="time" value="09:00" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                            <label class="text-sm font-medium">Place</label>
                            <input id="booking-place" placeholder="Delivery or meeting location" value="${item.location}" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                            <label class="text-sm font-medium">Duration (${item.rateType})</label>
                            <input id="booking-duration" type="number" min="1" value="1" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                        </div>
                        <div class="flex items-center justify-between bg-muted rounded-xl px-4 py-3">
                            <div class="text-sm text-muted-foreground">Rate</div>
                            <div class="font-semibold inline-flex items-center">${getIcon('indian-rupee', ['h-4', 'w-4'])}<span>${item.rate}</span><span class="text-xs text-muted-foreground">/${item.rateType}</span></div>
                        </div>
                        <div class="flex items-center justify-between rounded-xl px-4 py-3">
                            <div class="text-sm">Total</div>
                            <div id="booking-total" class="text-lg font-semibold inline-flex items-center"></div>
                        </div>
                        <button id="book-btn" class="inline-flex items-center justify-center whitespace-nowrap rounded-2xl text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-primary text-primary-foreground hover:bg-primary/90 h-10 px-4 py-2 w-full">
                            Confirm & Continue to Payment
                        </button>
                    </div>
                </div>
            `;
            container.appendChild(backBtn);
            container.appendChild(grid);

            setTimeout(() => {
                const updateTotals = () => {
                    const duration = Number(document.getElementById('booking-duration').value) || 0;
                    const total = item.rate * duration;
                    document.getElementById('booking-total').innerHTML = `${getIcon('indian-rupee', ['h-5', 'w-5'])}<span>${total}</span>`;
                };

                updateTotals();
                document.getElementById('booking-duration').oninput = updateTotals;
                document.getElementById('book-btn').onclick = () => {
                    const booking = {
                        itemId: item.id,
                        itemTitle: item.title,
                        date: document.getElementById('booking-date').value,
                        time: document.getElementById('booking-time').value,
                        place: document.getElementById('booking-place').value,
                        duration: Number(document.getElementById('booking-duration').value),
                        amount: item.rate * Number(document.getElementById('booking-duration').value),
                        userId: user?.id,
                        createdAt: Date.now()
                    };
                    bookings.push(booking);
                    saveData();
                    showToast('Booking confirmed');
                    view = "payment";
                    renderApp();
                };
            }, 0);

            return container;
        };

        const renderProfile = () => {
            const myListings = listings.filter(l => l.owner.id === (user?.id || 'me'));
            const myBookings = bookings.filter(b => b.userId === user?.id);

            const container = createEl('div', ['max-w-5xl', 'mx-auto', 'px-4', 'space-y-6']);
            
            // Profile section
            let profileSection = createEl('div', ['w-full', 'max-w-5xl', 'mx-auto', 'px-4']);
            profileSection.innerHTML = `
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-xl font-semibold tracking-tight">Your Profile</h2>
                    <span class="inline-flex items-center px-3 py-1 rounded-full text-xs bg-muted border">
                        ID: ${user?.id?.slice(0, 6) || ''}
                    </span>
                </div>
                <div class="grid md:grid-cols-3 gap-4">
                    <div class="bg-card text-card-foreground rounded-2xl border">
                        <div class="p-5 space-y-2">
                            <div class="flex items-center gap-3">
                                <div class="h-12 w-12 rounded-full bg-muted flex items-center justify-center">${getIcon('user')}</div>
                                <div>
                                    <div class="font-semibold">${user?.name || "You"}</div>
                                    <div class="text-xs text-muted-foreground">${user?.phone || ''}</div>
                                </div>
                            </div>
                            <div class="text-xs text-muted-foreground">Manage your listings & bookings.</div>
                        </div>
                    </div>
                    <div class="bg-card text-card-foreground rounded-2xl border md:col-span-2">
                        <div class="p-5">
                            <div class="font-semibold mb-3">Your Listings</div>
                            <div id="my-listings-grid" class="grid sm:grid-cols-2 gap-3"></div>
                        </div>
                    </div>
                </div>
            `;
            container.appendChild(profileSection);

            // Bookings section
            let bookingsSection = createEl('div', ['w-full', 'max-w-5xl', 'mx-auto', 'px-4']);
            bookingsSection.innerHTML = `
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-xl font-semibold tracking-tight">Your Bookings</h2>
                </div>
                <div id="my-bookings-grid" class="grid gap-3"></div>
            `;
            container.appendChild(bookingsSection);

            setTimeout(() => {
                const renderMyListings = () => {
                    const grid = document.getElementById('my-listings-grid');
                    grid.innerHTML = '';
                    if (myListings.length === 0) {
                        grid.innerHTML = `<div class="text-sm text-muted-foreground">No listings yet. Use "List Equipment" to add one.</div>`;
                        return;
                    }
                    myListings.forEach(item => {
                        const listingEl = createEl('div', ['p-3', 'border', 'rounded-xl', 'flex', 'items-center', 'gap-3']);
                        listingEl.innerHTML = `
                            <div class="h-16 w-24 rounded-lg bg-muted" style="background-image: url('${item.photo}'); background-size: cover; background-position: center;"></div>
                            <div class="flex-1">
                                <div class="text-sm font-medium leading-tight">${item.title}</div>
                                <div class="text-xs text-muted-foreground">${getIcon('indian-rupee', ['h-3', 'w-3'])}<span>${item.rate}</span>/${item.rateType} • ${item.location}</div>
                            </div>
                            <button class="inline-flex items-center justify-center whitespace-nowrap rounded-xl text-xs font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-destructive text-destructive-foreground hover:bg-destructive/90 h-8 px-3 py-2">Delete</button>
                        `;
                        listingEl.querySelector('button').onclick = () => {
                            listings = listings.filter(l => l.id !== item.id);
                            saveData();
                            showToast('Listing deleted');
                            renderApp();
                        };
                        grid.appendChild(listingEl);
                    });
                };

                const renderMyBookings = () => {
                    const grid = document.getElementById('my-bookings-grid');
                    grid.innerHTML = '';
                    if (myBookings.length === 0) {
                        grid.innerHTML = `<div class="text-sm text-muted-foreground">No bookings yet.</div>`;
                        return;
                    }
                    myBookings.forEach(b => {
                        const bookingEl = createEl('div', ['p-3', 'border', 'rounded-xl', 'flex', 'items-center', 'justify-between']);
                        bookingEl.innerHTML = `
                            <div class="text-sm">
                                <div class="font-medium">${b.itemTitle}</div>
                                <div class="text-xs text-muted-foreground inline-flex items-center gap-3">
                                    <span class="inline-flex items-center gap-1">${getIcon('calendar', ['h-3', 'w-3'])} ${b.date}</span>
                                    <span class="inline-flex items-center gap-1">${getIcon('clock', ['h-3', 'w-3'])} ${b.time}</span>
                                    <span class="inline-flex items-center gap-1">${getIcon('map-pin', ['h-3', 'w-3'])} ${b.place}</span>
                                </div>
                            </div>
                            <div class="font-semibold inline-flex items-center">${getIcon('indian-rupee', ['h-4', 'w-4'])}<span>${b.amount}</span></div>
                        `;
                        grid.appendChild(bookingEl);
                    });
                };
                renderMyListings();
                renderMyBookings();
            }, 0);

            return container;
        };

        const renderPayment = () => {
            const container = createEl('div', ['max-w-md', 'mx-auto', 'px-4']);
            const card = createEl('div', ['bg-card', 'text-card-foreground', 'rounded-2xl', 'shadow-sm', 'border', 'overflow-hidden']);
            const content = createEl('div', ['p-6', 'space-y-4']);
            content.innerHTML = `
                <h2 class="text-xl font-semibold">Payment</h2>
                <p class="text-sm text-muted-foreground">Choose a payment mode to complete your booking.</p>
                <div id="booking-summary" class="p-4 bg-gray-100 rounded-xl space-y-2">
                    <h3 class="font-semibold">Booking Summary</h3>
                    <p id="summary-text" class="text-sm text-muted-foreground">Click the button below to generate a summary.</p>
                    <button id="generate-summary-btn" class="inline-flex items-center justify-center whitespace-nowrap rounded-2xl text-xs font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-secondary text-secondary-foreground hover:bg-secondary/80 h-8 px-3 py-2 mt-2">✨ Generate Booking Summary</button>
                </div>
                <div class="grid gap-3">
                    <label class="text-sm font-medium">Mode</label>
                    <select id="payment-mode" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2">
                        <option value="UPI">UPI</option>
                        <option value="NetBanking">Net Banking</option>
                        <option value="Cash">Cash</option>
                    </select>
                </div>
                <div id="payment-details"></div>
                <button id="pay-btn" class="inline-flex items-center justify-center whitespace-nowrap rounded-2xl text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-primary text-primary-foreground hover:bg-primary/90 h-10 px-4 py-2 w-full">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="h-4 w-4 mr-2"><rect x="1" y="4" width="22" height="16" rx="2"/><path d="M1 10h22"/><path d="M1 15h22"/></svg>
                    Pay & Finish
                </button>
                <div class="text-xs text-muted-foreground text-center">A digital receipt will be available in your bookings.</div>
            `;
            card.appendChild(content);
            container.appendChild(card);
            
            setTimeout(() => {
                const modeSelect = document.getElementById('payment-mode');
                const detailsContainer = document.getElementById('payment-details');
                const lastBooking = bookings[bookings.length - 1];
                const item = listings.find(l => l.id === lastBooking.itemId);

                const renderDetails = () => {
                    const mode = modeSelect.value;
                    let html = '';
                    if (mode === 'UPI') {
                        html = `
                            <div class="grid gap-2">
                                <label class="text-sm font-medium">UPI ID</label>
                                <input type="text" value="user@upi" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2" placeholder="example@upi">
                                <div class="text-xs text-muted-foreground">We will generate a collect request to this UPI ID.</div>
                            </div>
                        `;
                    } else if (mode === 'NetBanking') {
                        html = `
                            <div class="grid gap-2">
                                <label class="text-sm font-medium">Bank</label>
                                <input type="text" value="SBI" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                                <label class="text-sm font-medium">Reference Note (optional)</label>
                                <input type="text" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                            </div>
                        `;
                    }
                    detailsContainer.innerHTML = html;
                };

                document.getElementById('generate-summary-btn').onclick = async () => {
                    const summaryEl = document.getElementById('summary-text');
                    const btn = document.getElementById('generate-summary-btn');
                    btn.disabled = true;
                    btn.innerHTML = 'Generating...';

                    const prompt = `Act as a helpful rental app assistant. Write a short, friendly, and concise booking summary for a user. The summary should include:
- The item title: "${lastBooking.itemTitle}"
- The date of rental: "${lastBooking.date}"
- The total amount due: "₹${lastBooking.amount}"
- The duration: "${lastBooking.duration} ${item.rateType}${lastBooking.duration > 1 ? 's' : ''}"
- The owner's name and phone number: "${item.owner.name}", "${item.owner.phone}"
Start the summary with "Your booking is ready!". Do not use a title or bullet points, just a simple paragraph.`;

                    try {
                        const response = await fetch(geminiApiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] }),
                        });
                        const result = await response.json();
                        const generatedText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                        if (generatedText) {
                            summaryEl.textContent = generatedText;
                        } else {
                            summaryEl.textContent = "Could not generate summary.";
                        }
                    } catch (error) {
                        summaryEl.textContent = "Error generating summary.";
                        console.error("Gemini API Error:", error);
                    } finally {
                        btn.disabled = false;
                        btn.innerHTML = '✨ Generate Booking Summary';
                    }
                };

                modeSelect.onchange = renderDetails;
                renderDetails();
                
                document.getElementById('pay-btn').onclick = () => {
                    view = 'home';
                    showToast('Payment successful!');
                    renderApp();
                };
            }, 0);

            return container;
        };

        const renderListEquipmentForm = () => {
            const form = createEl('form', ['grid', 'gap-3']);
            form.id = 'list-form';
            form.innerHTML = `
                <label class="text-sm font-medium">Title</label>
                <input id="list-title" name="title" placeholder="e.g. John Deere 5310" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                <label class="text-sm font-medium">Category</label>
                <select id="list-category" name="category" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2">
                    ${CATEGORIES.map(c => `<option value="${c}">${c}</option>`).join('')}
                </select>
                <label class="text-sm font-medium">Location</label>
                <input id="list-location" name="location" placeholder="City, State" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="text-sm font-medium">Rate Type</label>
                        <select name="rateType" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2">
                            <option value="day">Per Day</option>
                            <option value="hour">Per Hour</option>
                        </select>
                    </div>
                    <div>
                        <label class="text-sm font-medium">Rate (₹)</label>
                        <input name="rate" type="number" min="0" value="0" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                    </div>
                </div>
                <label class="text-sm font-medium">Photo URL (optional)</label>
                <input name="photo" placeholder="https://…" class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2">
                <div class="flex items-end gap-2">
                    <div class="flex-1">
                        <label class="text-sm font-medium">Description</label>
                        <textarea id="list-description" name="description" placeholder="Key features, condition, availability…" class="flex min-h-[80px] w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2"></textarea>
                    </div>
                    <button id="generate-desc-btn" type="button" class="inline-flex items-center justify-center whitespace-nowrap rounded-2xl text-xs font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-secondary text-secondary-foreground hover:bg-secondary/80 h-[40px] px-3 py-2">✨</button>
                </div>
                <button type="submit" class="inline-flex items-center justify-center whitespace-nowrap rounded-2xl text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 bg-primary text-primary-foreground hover:bg-primary/90 h-10 px-4 py-2 mt-2">
                    ${getIcon('plus-circle', ['h-4', 'w-4', 'mr-2'])} Create Listing
                </button>
            `;

            setTimeout(() => {
                const generateBtn = document.getElementById('generate-desc-btn');
                const titleInput = document.getElementById('list-title');
                const categorySelect = document.getElementById('list-category');
                const locationInput = document.getElementById('list-location');
                const descriptionTextarea = document.getElementById('list-description');

                generateBtn.onclick = async () => {
                    const title = titleInput.value;
                    const category = categorySelect.value;
                    const location = locationInput.value;

                    if (!title || !category || !location) {
                        showToast('Please fill in Title, Category, and Location.');
                        return;
                    }

                    generateBtn.disabled = true;
                    generateBtn.textContent = 'Generating...';

                    const prompt = `Act as a professional copywriter for farm equipment. Write a 50-word, compelling, and descriptive summary for a rental listing. The equipment is a '${title}' which is a '${category}' located in '${location}'. The description should be engaging and highlight its key benefits. Do not include a title, just the description.`;

                    try {
                        const response = await fetch(geminiApiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] }),
                        });
                        const result = await response.json();
                        const generatedText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                        if (generatedText) {
                            descriptionTextarea.value = generatedText;
                        } else {
                            showToast('Failed to generate description.');
                        }
                    } catch (error) {
                        showToast('Error generating description.');
                        console.error("Gemini API Error:", error);
                    } finally {
                        generateBtn.disabled = false;
                        generateBtn.innerHTML = '✨';
                    }
                };
            }, 0);

            return form;
        };
        
        const addListing = (formData) => {
            const title = formData.get('title');
            const location = formData.get('location');
            const rate = Number(formData.get('rate'));
            if (!title || !location || rate <= 0) return;

            const next = {
                id: uid(),
                createdAt: Date.now(),
                owner: { id: user?.id || "me", name: user?.name || "You", phone: user?.phone || "", rating: 4.5 },
                title,
                category: formData.get('category'),
                location,
                rateType: formData.get('rateType'),
                rate,
                photo: formData.get('photo') || placeholderPhoto(formData.get('category')),
                description: formData.get('description')
            };
            listings.unshift(next);
            saveData();
            showToast('Listing created');
            toggleModal(false);
            renderApp();
        };

        const placeholderPhoto = (category) => {
            const map = {
                Tractor: "https://images.unsplash.com/photo-1600703136490-4cb4df2813fc?q=80&w=1200&auto=format&fit=crop",
                Cultivator: "https://images.unsplash.com/photo-1590165482129-7d4aaf76e0d0?q=80&w=1200&auto=format&fit=crop",
                Harvester: "https://images.unsplash.com/photo-1516632664305-eda5d6a0a1f0?q=80&w=1200&auto=format&fit=crop",
                Seeder: "https://images.unsplash.com/photo-1571171637578-41bc2dd41cd2?q=80&w=1200&auto=format&fit=crop",
                Sprayer: "https://images.unsplash.com/photo-1628717343530-633785db247a?q=80&w=1200&auto=format&fit=crop",
                Trolley: "https://images.unsplash.com/photo-1618477461859-b8fd3b271e96?q=80&w=1200&auto=format&fit=crop",
                Plough: "https://images.unsplash.com/photo-1589079358338-086b70f7f8d9?q=80&w=1200&auto=format&fit=crop",
            };
            return map[category] || map["Tractor"];
        };
        
        const renderModal = () => {
            const modal = createEl('div', ['modal', 'fixed', 'inset-0', 'bg-black/40', 'backdrop-blur-sm', 'flex', 'items-center', 'justify-center', 'p-4', 'z-20', 'opacity-0', 'scale-95', 'pointer-events-none']);
            modal.id = 'modal';
            modal.innerHTML = `
                <div class="bg-background rounded-2xl w-full max-w-lg border shadow-xl">
                    <div class="flex items-center justify-between px-4 py-3 border-b">
                        <div id="modal-title" class="font-semibold"></div>
                        <button onclick="toggleModal(false)" class="p-1 rounded-full hover:bg-muted"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="h-4 w-4"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg></button>
                    </div>
                    <div id="modal-content" class="p-4"></div>
                </div>
            `;
            return modal;
        };

        const renderToast = () => {
            const toast = createEl('div', ['fixed', 'bottom-6', 'left-1/2', '-translate-x-1/2', 'bg-emerald-600', 'text-white', 'px-4', 'py-2', 'rounded-full', 'shadow-lg', 'transition-opacity', 'duration-300', 'ease-in-out', 'hidden', 'opacity-0']);
            toast.id = 'toast';
            return toast;
        };

        // Initialize on window load
        window.onload = () => {
            loadData();
            renderApp();
        };
    </script>
</body>
</html>
