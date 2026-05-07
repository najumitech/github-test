export default function Home() {
  return (
    <main className="min-h-screen bg-slate-950 text-white">

      {/* Navbar */}
      <nav className="flex items-center justify-between px-10 py-6 border-b border-slate-800">
        <h1 className="text-2xl font-bold text-sky-400">
          Najumi Cloud
        </h1>

        <div className="space-x-6">
          <a href="#">Home</a>
          <a href="#">Deploy</a>
          <a href="#">Docs</a>
        </div>
      </nav>

      {/* Hero */}
      <section className="max-w-7xl mx-auto px-10 py-24 grid md:grid-cols-2 gap-16 items-center">

        <div>
          <h2 className="text-6xl font-bold leading-tight text-sky-400">
            Deploy Modern Apps
            <br />
            on Najumi Cloud 🚀
          </h2>

          <p className="mt-6 text-slate-300 text-lg leading-8">
            Production-grade deployment testing infrastructure.
          </p>

          <button className="mt-8 bg-sky-400 text-black px-6 py-3 rounded-xl font-semibold hover:scale-105 transition">
            Start Deployment
          </button>
        </div>

        <div>
          <img
            src="/hero.jpg"
            alt="Hero"
            className="rounded-3xl shadow-2xl"
          />
        </div>

      </section>

    </main>
  );
}
