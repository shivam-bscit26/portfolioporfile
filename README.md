# portfolioporfile
import React, { useState, useEffect } from 'react';
import { Github, Linkedin, Mail, Phone, MapPin, Code, Database, Server, Sparkles, Send, ExternalLink } from 'lucide-react';

export default function Portfolio() {
  const [activeSection, setActiveSection] = useState('home');
  const [formData, setFormData] = useState({ name: '', email: '', message: '' });
  const [submitted, setSubmitted] = useState(false);
  const [mousePosition, setMousePosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e) => {
      setMousePosition({ x: e.clientX, y: e.clientY });
    };
    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, []);

  const skills = [
    { name: 'Python', icon: '🐍', level: 90 },
    { name: 'Full Stack', icon: '⚡', level: 85 },
    { name: 'Database', icon: '🗄️', level: 80 },
    { name: 'API Dev', icon: '🔌', level: 85 },
    { name: 'Research', icon: '🔬', level: 75 }
  ];

  const projects = [
    {
      title: 'Data Analysis Platform',
      description: 'Python-based data analysis tool with interactive visualizations',
      tech: ['Python', 'Pandas', 'Matplotlib'],
      link: 'https://github.com/shivam-bscit26'
    },
    {
      title: 'Full Stack Web App',
      description: 'Responsive web application with modern UI and RESTful API',
      tech: ['Python', 'Flask', 'JavaScript'],
      link: 'https://github.com/shivam-bscit26'
    },
    {
      title: 'JPMorgan Simulation',
      description: 'Software engineering job simulation project',
      tech: ['Python', 'Financial Tech'],
      link: 'https://github.com/shivam-bscit26'
    }
  ];

  const handleSubmit = () => {
    if (formData.name && formData.email && formData.message) {
      setSubmitted(true);
      setTimeout(() => setSubmitted(false), 3000);
      setFormData({ name: '', email: '', message: '' });
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900 text-white overflow-hidden">
      {/* Animated Background */}
      <div className="fixed inset-0 overflow-hidden pointer-events-none">
        <div 
          className="absolute w-96 h-96 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-pulse"
          style={{
            left: `${mousePosition.x - 192}px`,
            top: `${mousePosition.y - 192}px`,
            transition: 'all 0.3s ease-out'
          }}
        />
        <div className="absolute top-1/4 left-1/4 w-72 h-72 bg-cyan-500 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-pulse delay-1000" />
        <div className="absolute bottom-1/4 right-1/4 w-72 h-72 bg-pink-500 rounded-full mix-blend-multiply filter blur-3xl opacity-20 animate-pulse delay-2000" />
      </div>

      {/* Navigation */}
      <nav className="fixed top-0 w-full bg-slate-900/50 backdrop-blur-lg border-b border-purple-500/30 z-50">
        <div className="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
          <div className="text-2xl font-bold bg-gradient-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent">
            SD_DEV
          </div>
          <div className="flex gap-6">
            {['home', 'skills', 'projects', 'contact'].map((section) => (
              <button
                key={section}
                onClick={() => setActiveSection(section)}
                className={`capitalize transition-all ${
                  activeSection === section
                    ? 'text-cyan-400 border-b-2 border-cyan-400'
                    : 'text-gray-400 hover:text-white'
                }`}
              >
                {section}
              </button>
            ))}
          </div>
        </div>
      </nav>

      {/* Main Content */}
      <div className="relative z-10 pt-20">
        {/* Hero Section */}
        {activeSection === 'home' && (
          <section className="min-h-screen flex items-center justify-center px-6">
            <div className="max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
              {/* Profile Image */}
              <div className="flex justify-center">
                <div className="relative">
                  <div className="absolute inset-0 bg-gradient-to-r from-cyan-500 to-purple-500 rounded-full blur-2xl opacity-50 animate-pulse" />
                  <div className="relative w-80 h-80 rounded-full border-4 border-cyan-400 overflow-hidden shadow-2xl shadow-purple-500/50 bg-gradient-to-br from-purple-600 to-cyan-600 flex items-center justify-center">
                    <div className="text-9xl">👨‍💻</div>
                  </div>
                  <div className="absolute -bottom-4 -right-4 bg-gradient-to-r from-cyan-500 to-purple-500 rounded-full p-4 shadow-lg">
                    <Sparkles className="w-8 h-8" />
                  </div>
                </div>
              </div>

              {/* Hero Text */}
              <div className="space-y-6">
                <h1 className="text-6xl font-bold">
                  <span className="bg-gradient-to-r from-cyan-400 via-purple-400 to-pink-400 bg-clip-text text-transparent animate-pulse">
                    Shivam S Dubey
                  </span>
                </h1>
                <h2 className="text-3xl text-gray-300">Python Full Stack Developer</h2>
                <p className="text-xl text-gray-400 leading-relaxed">
                  Building Reliable Web Products with Clean & Efficient Code
                </p>
                <div className="flex gap-4 pt-4">
                  <a href="https://github.com/shivam-bscit26" target="_blank" rel="noopener noreferrer" 
                     className="bg-gradient-to-r from-cyan-500 to-purple-500 hover:from-cyan-600 hover:to-purple-600 px-6 py-3 rounded-full flex items-center gap-2 transition-all transform hover:scale-105 shadow-lg">
                    <Github className="w-5 h-5" /> GitHub
                  </a>
                  <a href="https://www.linkedin.com/in/shivam-s-dubey-391119343" target="_blank" rel="noopener noreferrer"
                     className="bg-gradient-to-r from-purple-500 to-pink-500 hover:from-purple-600 hover:to-pink-600 px-6 py-3 rounded-full flex items-center gap-2 transition-all transform hover:scale-105 shadow-lg">
                    <Linkedin className="w-5 h-5" /> LinkedIn
                  </a>
                </div>
                <div className="pt-6 space-y-2 text-gray-400">
                  <div className="flex items-center gap-2">
                    <MapPin className="w-5 h-5 text-cyan-400" />
                    Mumbai, Maharashtra, India
                  </div>
                  <div className="flex items-center gap-2">
                    <Phone className="w-5 h-5 text-cyan-400" />
                    8767237604
                  </div>
                  <div className="flex items-center gap-2">
                    <Mail className="w-5 h-5 text-cyan-400" />
                    shivamofficial956@gmail.com
                  </div>
                </div>
              </div>
            </div>
          </section>
        )}

        {/* Skills Section */}
        {activeSection === 'skills' && (
          <section className="min-h-screen flex items-center justify-center px-6 py-20">
            <div className="max-w-5xl mx-auto">
              <h2 className="text-5xl font-bold text-center mb-16 bg-gradient-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent">
                Skills & Expertise
              </h2>
              <div className="grid gap-8">
                {skills.map((skill, index) => (
                  <div key={index} className="bg-slate-800/50 backdrop-blur-lg border border-purple-500/30 rounded-2xl p-6 hover:border-cyan-400/50 transition-all transform hover:scale-105">
                    <div className="flex items-center justify-between mb-4">
                      <div className="flex items-center gap-4">
                        <span className="text-4xl">{skill.icon}</span>
                        <span className="text-2xl font-semibold">{skill.name}</span>
                      </div>
                      <span className="text-cyan-400 text-xl font-bold">{skill.level}%</span>
                    </div>
                    <div className="w-full bg-slate-700 rounded-full h-3 overflow-hidden">
                      <div 
                        className="h-full bg-gradient-to-r from-cyan-500 to-purple-500 rounded-full transition-all duration-1000 ease-out"
                        style={{ width: `${skill.level}%` }}
                      />
                    </div>
                  </div>
                ))}
              </div>
              <div className="mt-12 bg-slate-800/50 backdrop-blur-lg border border-purple-500/30 rounded-2xl p-8">
                <h3 className="text-2xl font-bold mb-4 text-cyan-400">Education</h3>
                <p className="text-xl text-gray-300">Bachelor of Science - Information Technology</p>
                <p className="text-gray-400">University of Mumbai (2023 - 2026)</p>
              </div>
            </div>
          </section>
        )}

        {/* Projects Section */}
        {activeSection === 'projects' && (
          <section className="min-h-screen flex items-center justify-center px-6 py-20">
            <div className="max-w-6xl mx-auto">
              <h2 className="text-5xl font-bold text-center mb-16 bg-gradient-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent">
                Featured Projects
              </h2>
              <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                {projects.map((project, index) => (
                  <div key={index} className="bg-slate-800/50 backdrop-blur-lg border border-purple-500/30 rounded-2xl p-6 hover:border-cyan-400/50 transition-all transform hover:scale-105 hover:shadow-2xl hover:shadow-cyan-500/20">
                    <div className="flex items-center justify-between mb-4">
                      <Code className="w-8 h-8 text-cyan-400" />
                      <a href={project.link} target="_blank" rel="noopener noreferrer" className="text-purple-400 hover:text-cyan-400 transition-colors">
                        <ExternalLink className="w-6 h-6" />
                      </a>
                    </div>
                    <h3 className="text-2xl font-bold mb-3">{project.title}</h3>
                    <p className="text-gray-400 mb-4">{project.description}</p>
                    <div className="flex flex-wrap gap-2">
                      {project.tech.map((tech, i) => (
                        <span key={i} className="bg-gradient-to-r from-cyan-500/20 to-purple-500/20 border border-cyan-400/30 px-3 py-1 rounded-full text-sm">
                          {tech}
                        </span>
                      ))}
                    </div>
                  </div>
                ))}
              </div>
              <div className="text-center mt-12">
                <a href="https://github.com/shivam-bscit26" target="_blank" rel="noopener noreferrer"
                   className="inline-block bg-gradient-to-r from-cyan-500 to-purple-500 hover:from-cyan-600 hover:to-purple-600 px-8 py-4 rounded-full text-xl font-semibold transition-all transform hover:scale-105 shadow-lg">
                  View All Projects on GitHub
                </a>
              </div>
            </div>
          </section>
        )}

        {/* Contact Section */}
        {activeSection === 'contact' && (
          <section className="min-h-screen flex items-center justify-center px-6 py-20">
            <div className="max-w-4xl mx-auto w-full">
              <h2 className="text-5xl font-bold text-center mb-16 bg-gradient-to-r from-cyan-400 to-purple-400 bg-clip-text text-transparent">
                Get In Touch
              </h2>
              <div className="bg-slate-800/50 backdrop-blur-lg border border-purple-500/30 rounded-2xl p-8">
                {submitted ? (
                  <div className="text-center py-12">
                    <div className="text-6xl mb-4">✨</div>
                    <h3 className="text-3xl font-bold text-cyan-400 mb-2">Message Sent!</h3>
                    <p className="text-gray-400">I'll get back to you soon.</p>
                  </div>
                ) : (
                  <div className="space-y-6">
                    <div>
                      <label className="block text-sm font-medium mb-2 text-gray-300">Name</label>
                      <input
                        type="text"
                        value={formData.name}
                        onChange={(e) => setFormData({...formData, name: e.target.value})}
                        className="w-full bg-slate-900/50 border border-purple-500/30 rounded-lg px-4 py-3 focus:outline-none focus:border-cyan-400 transition-colors"
                      />
                    </div>
                    <div>
                      <label className="block text-sm font-medium mb-2 text-gray-300">Email</label>
                      <input
                        type="email"
                        value={formData.email}
                        onChange={(e) => setFormData({...formData, email: e.target.value})}
                        className="w-full bg-slate-900/50 border border-purple-500/30 rounded-lg px-4 py-3 focus:outline-none focus:border-cyan-400 transition-colors"
                      />
                    </div>
                    <div>
                      <label className="block text-sm font-medium mb-2 text-gray-300">Message</label>
                      <textarea
                        rows="5"
                        value={formData.message}
                        onChange={(e) => setFormData({...formData, message: e.target.value})}
                        className="w-full bg-slate-900/50 border border-purple-500/30 rounded-lg px-4 py-3 focus:outline-none focus:border-cyan-400 transition-colors"
                      />
                    </div>
                    <button
                      onClick={handleSubmit}
                      className="w-full bg-gradient-to-r from-cyan-500 to-purple-500 hover:from-cyan-600 hover:to-purple-600 px-6 py-4 rounded-lg flex items-center justify-center gap-2 transition-all transform hover:scale-105 shadow-lg text-lg font-semibold"
                    >
                      <Send className="w-5 h-5" />
                      Send Message
                    </button>
                  </div>
                )}
              </div>
            </div>
          </section>
        )}
      </div>

      {/* Footer */}
      <footer className="relative z-10 border-t border-purple-500/30 bg-slate-900/50 backdrop-blur-lg py-8 mt-20">
        <div className="max-w-7xl mx-auto px-6 text-center">
          <p className="text-gray-400">© 2025 Shivam S Dubey. Building the future, one line of code at a time.</p>
        </div>
      </footer>
    </div>
  );
}
