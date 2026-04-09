export default function ModernWebsiteTemplate() {
  const features = [
    {
      title: "Fast Setup",
      desc: "Launch quickly with a clean, responsive layout and reusable sections.",
    },
    {
      title: "Modern Design",
      desc: "Built with a polished UI, strong spacing, and mobile-first structure.",
    },
    {
      title: "Easy to Customize",
      desc: "Swap text, colors, sections, and calls to action to match your brand.",
    },
  ];

  const plans = [
    {
      name: "Starter",
      price: "$19",
      points: ["1 project", "Basic analytics", "Email support"],
    },
    {
      name: "Pro",
      price: "$49",
      points: ["10 projects", "Advanced analytics", "Priority support"],
      featured: true,
    },
    {
      name: "Enterprise",
      price: "$99",
      points: ["Unlimited projects", "Custom reports", "Dedicated support"],
    },
  ];

  return (
    <div className="min-h-screen bg-slate-950 text-white">
      <header className="sticky top-0 z-20 border-b border-white/10 bg-slate-950/80 backdrop-blur">
        <div className="mx-auto flex max-w-7xl items-center justify-between px-6 py-4">
          <div className="text-xl font-semibold tracking-tight">NovaSite</div>
          <nav className="hidden gap-6 text-sm text-white/80 md:flex">
            <a href="#features" className="transition hover:text-white">Features</a>
            <a href="#pricing" className="transition hover:text-white">Pricing</a>
            <a href="#about" className="transition hover:text-white">About</a>
            <a href="#contact" className="transition hover:text-white">Contact</a>
          </nav>
          <button className="rounded-2xl bg-white px-4 py-2 text-sm font-medium text-slate-900 shadow-lg transition hover:scale-[1.02]">
            Get Started
          </button>
        </div>
      </header>

      <main>
        <section className="relative overflow-hidden">
          <div className="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(255,255,255,0.18),transparent_25%),radial-gradient(circle_at_left,rgba(59,130,246,0.25),transparent_30%)]" />
          <div className="relative mx-auto grid max-w-7xl gap-12 px-6 py-24 md:grid-cols-2 md:items-center md:py-32">
            <div>
              <p className="mb-4 inline-flex rounded-full border border-white/15 bg-white/5 px-3 py-1 text-xs uppercase tracking-[0.25em] text-white/70">
                Modern website template
              </p>
              <h1 className="max-w-xl text-4xl font-semibold leading-tight md:text-6xl">
                Build a clean website that looks sharp on every screen.
              </h1>
              <p className="mt-6 max-w-lg text-base leading-7 text-white/70 md:text-lg">
                This starter page includes a hero section, feature cards, pricing,
                about section, and contact area — all in one file for quick editing.
              </p>
              <div className="mt-8 flex flex-wrap gap-4">
                <button className="rounded-2xl bg-white px-5 py-3 font-medium text-slate-900 shadow-xl transition hover:scale-[1.02]">
                  Start Free
                </button>
                <button className="rounded-2xl border border-white/15 bg-white/5 px-5 py-3 font-medium text-white transition hover:bg-white/10">
                  View Demo
                </button>
              </div>
            </div>

            <div className="rounded-3xl border border-white/10 bg-white/5 p-4 shadow-2xl backdrop-blur">
              <div className="rounded-[1.5rem] border border-white/10 bg-slate-900 p-6">
                <div className="mb-6 flex items-center gap-2">
                  <span className="h-3 w-3 rounded-full bg-white/40" />
                  <span className="h-3 w-3 rounded-full bg-white/20" />
                  <span className="h-3 w-3 rounded-full bg-white/10" />
                </div>
                <div className="grid gap-4">
                  <div className="rounded-2xl border border-white/10 bg-white/5 p-4">
                    <div className="text-sm text-white/60">Traffic Overview</div>
                    <div className="mt-2 text-3xl font-semibold">128K</div>
                    <div className="mt-1 text-sm text-emerald-300">+18.2% this month</div>
                  </div>
                  <div className="grid gap-4 md:grid-cols-2">
                    <div className="rounded-2xl border border-white/10 bg-white/5 p-4">
                      <div className="text-sm text-white/60">Conversion</div>
                      <div className="mt-2 text-2xl font-semibold">7.4%</div>
                    </div>
                    <div className="rounded-2xl border border-white/10 bg-white/5 p-4">
                      <div className="text-sm text-white/60">Active Users</div>
                      <div className="mt-2 text-2xl font-semibold">4,892</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section id="features" className="mx-auto max-w-7xl px-6 py-20">
          <div className="mb-10 max-w-2xl">
            <h2 className="text-3xl font-semibold md:text-4xl">Everything you need to get started</h2>
            <p className="mt-3 text-white/70">
              A flexible layout you can turn into a company site, portfolio, SaaS landing page, or internal project page.
            </p>
          </div>
          <div className="grid gap-6 md:grid-cols-3">
            {features.map((feature) => (
              <div key={feature.title} className="rounded-3xl border border-white/10 bg-white/5 p-6 shadow-lg">
                <h3 className="text-xl font-semibold">{feature.title}</h3>
                <p className="mt-3 leading-7 text-white/70">{feature.desc}</p>
              </div>
            ))}
          </div>
        </section>

        <section id="pricing" className="mx-auto max-w-7xl px-6 py-20">
          <div className="mb-10 flex flex-col gap-4 md:flex-row md:items-end md:justify-between">
            <div>
              <h2 className="text-3xl font-semibold md:text-4xl">Simple pricing</h2>
              <p className="mt-3 text-white/70">Choose a plan and adjust the content to fit your business.</p>
            </div>
            <div className="rounded-full border border-white/10 bg-white/5 px-4 py-2 text-sm text-white/70">
              Monthly billing
            </div>
          </div>

          <div className="grid gap-6 md:grid-cols-3">
            {plans.map((plan) => (
              <div
                key={plan.name}
                className={`rounded-3xl border p-6 shadow-xl ${
                  plan.featured
                    ? "border-white/30 bg-white text-slate-900"
                    : "border-white/10 bg-white/5 text-white"
                }`}
              >
                <div className="flex items-center justify-between">
                  <h3 className="text-xl font-semibold">{plan.name}</h3>
                  {plan.featured && (
                    <span className="rounded-full bg-slate-900 px-3 py-1 text-xs font-medium text-white">
                      Popular
                    </span>
                  )}
                </div>
                <div className="mt-6 text-4xl font-semibold">{plan.price}<span className="text-base font-normal">/mo</span></div>
                <ul className={`mt-6 space-y-3 text-sm ${plan.featured ? "text-slate-700" : "text-white/75"}`}>
                  {plan.points.map((point) => (
                    <li key={point}>• {point}</li>
                  ))}
                </ul>
                <button
                  className={`mt-8 w-full rounded-2xl px-4 py-3 font-medium transition hover:scale-[1.01] ${
                    plan.featured
                      ? "bg-slate-900 text-white"
                      : "border border-white/15 bg-white/10 text-white"
                  }`}
                >
                  Choose {plan.name}
                </button>
              </div>
            ))}
          </div>
        </section>

        <section id="about" className="mx-auto grid max-w-7xl gap-8 px-6 py-20 md:grid-cols-2 md:items-center">
          <div>
            <h2 className="text-3xl font-semibold md:text-4xl">Designed for startups, teams, and personal brands</h2>
            <p className="mt-4 leading-7 text-white/70">
              Use this page as your base and replace the placeholder copy with your own company details, screenshots, customer stories, and calls to action.
            </p>
          </div>
          <div className="rounded-3xl border border-white/10 bg-white/5 p-8 shadow-xl">
            <div className="grid gap-6 sm:grid-cols-2">
              <div>
                <div className="text-3xl font-semibold">99.9%</div>
                <div className="mt-2 text-sm text-white/65">Reliability target</div>
              </div>
              <div>
                <div className="text-3xl font-semibold">24/7</div>
                <div className="mt-2 text-sm text-white/65">Support coverage</div>
              </div>
              <div>
                <div className="text-3xl font-semibold">10k+</div>
                <div className="mt-2 text-sm text-white/65">Users supported</div>
              </div>
              <div>
                <div className="text-3xl font-semibold">4.9/5</div>
                <div className="mt-2 text-sm text-white/65">Average rating</div>
              </div>
            </div>
          </div>
        </section>

        <section id="contact" className="mx-auto max-w-4xl px-6 py-20">
          <div className="rounded-3xl border border-white/10 bg-white/5 p-8 shadow-2xl md:p-10">
            <h2 className="text-3xl font-semibold">Let’s build something great</h2>
            <p className="mt-3 max-w-2xl text-white/70">
              Replace this with your contact form, sales message, booking link, or support details.
            </p>
            <div className="mt-8 grid gap-4 md:grid-cols-[1fr_auto]">
              <input
                type="email"
                placeholder="Enter your email"
                className="rounded-2xl border border-white/10 bg-slate-900 px-4 py-3 text-white outline-none ring-0 placeholder:text-white/35"
              />
              <button className="rounded-2xl bg-white px-5 py-3 font-medium text-slate-900 transition hover:scale-[1.02]">
                Contact Us
              </button>
            </div>
          </div>
        </section>
      </main>

      <footer className="border-t border-white/10 px-6 py-8 text-center text-sm text-white/50">
        © 2026 NovaSite. All rights reserved.
      </footer>
    </div>
  );
}
