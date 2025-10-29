import { FlagTriangleRight, Menu, X } from 'lucide-react';
import { useState } from 'react';

export function PitstopHeader() {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);

  return (
    <header className="fixed top-0 left-0 right-0 z-50 bg-black/90 backdrop-blur-md border-b border-zinc-800">
      <div className="container mx-auto px-4">
        <div className="flex items-center justify-between h-20">
          {/* Logo */}
          <div className="flex items-center gap-3">
            <div className="bg-gradient-to-br from-red-600 to-red-700 p-2 rounded-sm">
              <FlagTriangleRight className="w-6 h-6 text-white" />
            </div>
            <div>
              <div className="text-white tracking-wider uppercase">PITSTOP</div>
              <div className="text-zinc-400 text-xs tracking-widest">REALTY</div>
            </div>
          </div>

          {/* Desktop Navigation */}
          <nav className="hidden md:flex items-center gap-8">
            <a href="#home" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
              Home
            </a>
            <a href="#about" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
              About
            </a>
            <a href="#dashboard" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
              Technology
            </a>
            <a href="#contact" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
              Contact
            </a>
          </nav>

          <div className="hidden md:flex items-center gap-4">
            <button className="px-6 py-2 text-zinc-300 hover:text-white transition-colors tracking-wide uppercase text-sm">
              Sign In
            </button>
            <button className="px-6 py-2 bg-red-600 text-white hover:bg-red-700 transition-all tracking-wide uppercase text-sm relative overflow-hidden group">
              <span className="relative z-10">Get Started</span>
              <div className="absolute inset-0 bg-gradient-to-r from-red-700 to-red-600 translate-x-[-100%] group-hover:translate-x-0 transition-transform duration-300"></div>
            </button>
          </div>

          {/* Mobile Menu Button */}
          <button
            className="md:hidden p-2 text-white"
            onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
          >
            {mobileMenuOpen ? <X className="w-6 h-6" /> : <Menu className="w-6 h-6" />}
          </button>
        </div>

        {/* Mobile Menu */}
        {mobileMenuOpen && (
          <nav className="md:hidden py-6 border-t border-zinc-800">
            <div className="flex flex-col gap-4">
              <a href="#home" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
                Home
              </a>
              <a href="#about" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
                About
              </a>
              <a href="#dashboard" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
                Technology
              </a>
              <a href="#contact" className="text-zinc-300 hover:text-red-500 transition-colors tracking-wide uppercase text-sm">
                Contact
              </a>
              <button className="px-6 py-2 text-zinc-300 hover:text-white transition-colors tracking-wide uppercase text-sm text-left">
                Sign In
              </button>
              <button className="px-6 py-2 bg-red-600 text-white hover:bg-red-700 transition-colors tracking-wide uppercase text-sm">
                Get Started
              </button>
            </div>
          </nav>
        )}
      </div>
    </header>
  );
}
