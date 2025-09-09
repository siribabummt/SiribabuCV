<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SiriBabu Kappari - Medical Device Engineer</title>
  <link rel="stylesheet" href="tailwind.css">
  <script src="https://cdn.jsdelivr.net/npm/react@18.2.0/umd/react.production.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/react-dom@18.2.0/umd/react-dom.production.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/babel-standalone@7.22.10/babel.min.js"></script>
</head>
<body className="bg-gray-50 font-sans">
  <div id="root"></div>
  <script type="text/babel">
    function App() {
      return (
        <div className="min-h-screen flex flex-col">
          {/* Navbar */}
          <nav className="bg-gray-900 text-white p-4 sticky top-0 z-10 shadow-md">
            <div className="container mx-auto flex justify-between items-center">
              <h1 className="text-2xl font-semibold">SiriBabu Kappari</h1>
              <div className="space-x-6">
                <a href="#home" className="hover:text-blue-400">Home</a>
                <a href="#about" className="hover:text-blue-400">About</a>
                <a href="#skills" className="hover:text-blue-400">Skills</a>
                <a href="#experience" className="hover:text-blue-400">Experience</a>
                <a href="#projects" className="hover:text-blue-400">Projects</a>
                <a href="#contact" className="hover:text-blue-400">Contact</a>
              </div>
            </div>
          </nav>

          {/* Home */}
          <section id="home" className="bg-gradient-to-r from-blue-800 to-blue-600 text-white py-24 text-center">
            <div className="container mx-auto px-4">
              <h1 className="text-4xl md:text-5xl font-bold mb-4">SiriBabu Kappari</h1>
              <h2 className="text-xl md:text-2xl mb-6">Medical Device Engineer | NABL Accreditation Specialist | ISO Standards Expert</h2>
              <p className="text-lg max-w-2xl mx-auto mb-8">Engineering quality, compliance, and innovation in medical devices and laboratories. With 17+ years of experience, I bridge technology and global standards.</p>
              <div className="space-x-4">
                <a href="#contact" className="bg-blue-500 text-white px-6 py-3 rounded-lg hover:bg-blue-600">Get In Touch</a>
                <a href="#cv" className="bg-gray-500 text-white px-6 py-3 rounded-lg hover:bg-gray-600">Download CV</a>
              </div>
            </div>
          </section>

          {/* About Me */}
          <section id="about" className="py-16 bg-white">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center text-gray-800">About Me</h2>
              <p className="text-lg text-gray-600 max-w-3xl mx-auto mb-6">Results-oriented Medical Device Engineer & Accreditation Specialist with 17+ years of experience in medical device development, quality systems, laboratory accreditation, and global compliance standards.</p>
              <p className="text-lg text-gray-600 max-w-3xl mx-auto mb-6">Currently serving as Assistant Director at NABL, I lead laboratory accreditation programs compliant with ISO/IEC 17025, 17011, 17043, and 17034, driving excellence in quality and compliance.</p>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mt-8">
                <div className="text-center bg-gray-100 p-6 rounded-lg shadow">
                  <p className="text-2xl font-bold text-blue-600">17+</p>
                  <p>Years Experience</p>
                </div>
                <div className="text-center bg-gray-100 p-6 rounded-lg shadow">
                  <p className="text-2xl font-bold text-blue-600">Multiple</p>
                  <p>Certifications</p>
                </div>
                <div className="text-center bg-gray-100 p-6 rounded-lg shadow">
                  <p className="text-2xl font-bold text-blue-600">Assistant Director</p>
                  <p>Current Role</p>
                </div>
              </div>
            </div>
          </section>

          {/* Core Competencies */}
          <section id="skills" className="py-16 bg-gray-100">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center text-gray-800">Core Competencies</h2>
              <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">NABL Accreditation & Conformity Assessment</h3>
                  <p className="text-gray-600">ISO/IEC 17025, 17011, 17043, 17034 – Proficiency: 98%</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">ISO Standards & Quality Management</h3>
                  <p className="text-gray-600">ISO 13485:2016, quality systems, regulatory compliance – Proficiency: 95%</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">Medical Device Engineering</h3>
                  <p className="text-gray-600">Stent (316 LVM, L605), PTCA balloon dev – Proficiency: 92%</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">Manufacturing Process Design</h3>
                  <p className="text-gray-600">End-to-end process & controls – Proficiency: 90%</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">Laboratory Assessments</h3>
                  <p className="text-gray-600">Technical evaluations, continuous improvement – Proficiency: 88%</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">Leadership & Training</h3>
                  <p className="text-gray-600">Capacity building, awareness – Proficiency: 85%</p>
                </div>
              </div>
            </div>
          </section>

          {/* Technical Competencies */}
          <section className="py-16 bg-white">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center text-gray-800">Technical Competencies</h2>
              <div className="flex flex-wrap gap-3 justify-center">
                {[
                  'ISO/IEC 17025', 'ISO/IEC 17011', 'ISO/IEC 17043', 'ISO 17034', 'ISO 13485:2016',
                  'NABL Accreditation', 'NDT Level II', 'Metallurgy & Materials', 'PTCA Development',
                  'Stent Manufacturing (316 LVM, L605)', 'Quality Control', 'Laboratory Assessment',
                  'Conformity Assessment', 'Technical Evaluations', 'R&D Management'
                ].map(skill => (
                  <span key={skill} className="bg-blue-100 text-blue-800 px-4 py-2 rounded-full text-sm">{skill}</span>
                ))}
              </div>
            </div>
          </section>

          {/* Professional Experience */}
          <section id="experience" className="py-16 bg-gray-100">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center text-gray-800">Professional Experience</h2>
              <div className="space-y-8">
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-xl mb-2">Assistant Director / Accreditation Officer</h3>
                  <p className="text-gray-600">NABL, Gurgaon, India | Oct 2016 – Present</p>
                  <ul className="list-disc pl-5 mt-4 text-gray-600">
                    <li>Lead laboratory accreditation programs (ISO/IEC 17025, 17011, 17043, 17034)</li>
                    <li>Review applications, quality manuals, and technical documents</li>
                    <li>Coordinate with CABs, conduct assessments, drive improvement</li>
                    <li>Prepare summaries, lead awareness & training programs</li>
                  </ul>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-xl mb-2">New Product Development Manager</h3>
                  <p className="text-gray-600">S3V Vascular Technology, Mysore, India | Jun 2014 – Nov 2016</p>
                  <ul className="list-disc pl-5 mt-4 text-gray-600">
                    <li>Designed/executed PTCA and stent manufacturing (ISO 13485)</li>
                    <li>Conducted R&D for cardiovascular devices</li>
                    <li>Managed product lifecycle, led cross-functional teams</li>
                  </ul>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-xl mb-2">Assistant Product Manager – Stent Division</h3>
                  <p className="text-gray-600">Eurocor Asia Sdn. Bhd., Malaysia | Jan 2013 – May 2014</p>
                  <ul className="list-disc pl-5 mt-4 text-gray-600">
                    <li>Established manufacturing units, validated processes</li>
                    <li>Developed PTCA balloon catheters</li>
                    <li>Implemented global quality controls</li>
                  </ul>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <h3 className="font-bold text-xl mb-2">Assistant Manager – Stent Division</h3>
                  <p className="text-gray-600">Relisys Medical Devices Ltd., Hyderabad, India | Jan 2008 – Dec 2012</p>
                  <ul className="list-disc pl-5 mt-4 text-gray-600">
                    <li>Managed production (compliance to ISO 13485)</li>
                    <li>Conducted metallurgical R&D</li>
                    <li>Strengthened QA, process control</li>
                  </ul>
                </div>
              </div>
            </div>
          </section>

          {/* Key Projects & Initiatives */}
          <section id="projects" className="py-16 bg-white">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center text-gray-800">Key Projects & Initiatives</h2>
              <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div className="bg-gray-100 p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">Stent Manufacturing & Testing Laboratory Setup</h3>
                  <p className="text-gray-600">2014-2016</p>
                  <p className="text-gray-600 mt-2">Established manufacturing and quality testing protocols for cardiovascular stents, ensuring ISO 13485 compliance.</p>
                </div>
                <div className="bg-gray-100 p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">NABL Accreditation Process Framework</h3>
                  <p className="text-gray-600">2016-Present</p>
                  <p className="text-gray-600 mt-2">Developed standardized procedures for laboratory accreditation, enhancing compliance and quality.</p>
                </div>
                <div className="bg-gray-100 p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">Medical Device Quality Management Training</h3>
                  <p className="text-gray-600">2023-2024</p>
                  <p className="text-gray-600 mt-2">Created training modules on ISO standards and regulatory compliance for medical device professionals.</p>
                </div>
                <div className="bg-gray-100 p-6 rounded-lg shadow">
                  <h3 className="font-bold text-lg mb-2">PTCA Balloon Catheter Development</h3>
                  <p className="text-gray-600">2024-2025</p>
                  <p className="text-gray-600 mt-2">Led R&D for advanced PTCA balloon catheters, focusing on material and process innovation.</p>
                </div>
              </div>
            </div>
          </section>

          {/* Key Achievements */}
          <section className="py-16 bg-gray-100">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center text-gray-800">Key Achievements</h2>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6 text-center">
                <div className="bg-white p-6 rounded-lg shadow">
                  <p className="text-2xl font-bold text-blue-600">17+</p>
                  <p>Years Experience</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <p className="text-2xl font-bold text-blue-600">100+</p>
                  <p>Laboratory Assessments</p>
                </div>
                <div className="bg-white p-6 rounded-lg shadow">
                  <p className="text-2xl font-bold text-blue-600">6+</p>
                  <p>ISO Standards Expertise</p>
                </div>
              </div>
            </div>
          </section>

          {/* Contact */}
          <section id="contact" className="py-16 bg-gradient-to-r from-blue-800 to-blue-600 text-white">
            <div className="container mx-auto px-4">
              <h2 className="text-3xl font-bold mb-8 text-center">Get In Touch</h2>
              <div className="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <div>
                  <p className="mb-4"><strong>Email:</strong> <a href="mailto:siribabummt@gmail.com" className="underline hover:text-blue-300">siribabummt@gmail.com</a></p>
                  <p className="mb-4"><strong>Phone:</strong> <a href="tel:+917204321089" className="underline hover:text-blue-300">+91 7204321089</a></p>
                  <p className="mb-4"><strong>Location:</strong> Bengaluru, India</p>
                  <p className="mb-4"><strong>LinkedIn:</strong> <a href="https://linkedin.com/in/siribabukappari" target="_blank" rel="noopener noreferrer" className="underline hover:text-blue-300">Connect on LinkedIn</a></p>
                </div>
                <div>
                  <h3 className="text-xl font-bold mb-4">Send a Message</h3>
                  <div className="space-y-4">
                    <input type="text" placeholder="Full Name" className="w-full p-3 rounded-lg text-gray-800" />
                    <input type="email" placeholder="Email Address" className="w-full p-3 rounded-lg text-gray-800" />
                    <input type="text" placeholder="Subject" className="w-full p-3 rounded-lg text-gray-800" />
                    <textarea placeholder="Message" className="w-full p-3 rounded-lg text-gray-800 h-32"></textarea>
                    <button className="bg-blue-500 text-white px-6 py-3 rounded-lg hover:bg-blue-600 w-full">Send Message</button>
                  </div>
                </div>
              </div>
            </div>
          </section>

          {/* Footer */}
          <footer className="bg-gray-900 text-white py-8 text-center">
            <div className="container mx-auto px-4">
              <p className="text-lg mb-2">SiriBabu Kappari</p>
              <p className="text-gray-400 mb-4">Dedicated to advancing healthcare through precision engineering, quality assurance, and regulatory excellence.</p>
              <div className="flex justify-center space-x-4 mb-4">
                <a href="#about" className="text-gray-400 hover:text-blue-400">About</a>
                <a href="#skills" className="text-gray-400 hover:text-blue-400">Skills</a>
                <a href="#experience" className="text-gray-400 hover:text-blue-400">Experience</a>
                <a href="#projects" className="text-gray-400 hover:text-blue-400">Projects</a>
                <a href="#contact" className="text-gray-400 hover:text-blue-400">Contact</a>
              </div>
              <p>© 2025 SiriBabu Kappari. All rights reserved.</p>
            </div>
          </footer>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
