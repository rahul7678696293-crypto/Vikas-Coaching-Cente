# Vikas-Coaching-Cente
THis Is File Use Coaching Center
</doctype Html>
<head>

</head>
<body>


<section id="how-it-works" className="mt-12">
<h3 className="text-2xl font-bold">How it works</h3>
<div className="mt-6 grid md:grid-cols-3 gap-6">
<div className="bg-white p-5 rounded-lg shadow-sm">
<div className="font-semibold">1. Choose Plan</div>
<div className="text-sm text-gray-600 mt-2">Select a plan based on your needs and term.</div>
</div>
<div className="bg-white p-5 rounded-lg shadow-sm">
<div className="font-semibold">2. Get Quote</div>
<div className="text-sm text-gray-600 mt-2">Enter basic info and get an instant estimate.</div>
</div>
<div className="bg-white p-5 rounded-lg shadow-sm">
<div className="font-semibold">3. Buy & Manage</div>
<div className="text-sm text-gray-600 mt-2">Complete purchase online and manage policy via portal.</div>
</div>
</div>
</section>


{/* QUOTE FORM */}
<section id="get-quote" className="mt-12 bg-white p-6 rounded-lg shadow-sm">
<h3 className="text-xl font-bold">Get a quick quote</h3>
<form className="mt-4 grid md:grid-cols-3 gap-4">
<div>
<label className="text-sm font-medium">Full name</label>
<input className="mt-1 block w-full border rounded px-3 py-2" placeholder="Your full name" />
</div>
<div>
<label className="text-sm font-medium">Age</label>
<input type="number" className="mt-1 block w-full border rounded px-3 py-2" placeholder="Age" />
</div>
<div>
<label className="text-sm font-medium">Sum assured (₹)</label>
<select className="mt-1 block w-full border rounded px-3 py-2">
<option>5,00,000</option>
<option>10,00,000</option>
<option>25,00,000</option>
</select>
</div>


<div className="md:col-span-3 flex gap-3 mt-2">
<button type="button" className="bg-blue-700 text-white px-4 py-2 rounded">Show Estimate</button>
<button type="button" className="border px-4 py-2 rounded">Call Me</button>
</div>
</form>
</section>


{/* CONTACT */}
<section id="contact" className="mt-12 grid md:grid-cols-2 gap-6 items-start">
<div className="bg-white p-6 rounded-lg shadow-sm">
<h4 className="font-semibold">Contact our support</h4>
<p className="text-sm text-gray-600 mt-2">For policy servicing and claims, reach out to our customer care team.</p>
<ul className="mt-4 text-sm text-gray-700 space-y-2">
<li>Phone: 1800-XXX-XXXX</li>
<li>Email: support@example.com</li>
<li>Office: 123 Insurance St, City</li>
</ul>
</div>


<div className="bg-white p-6 rounded-lg shadow-sm">
<h4 className="font-semibold">Feedback</h4>
<textarea className="w-full border rounded p-3 mt-2" rows="6" placeholder="Tell us how we did"></textarea>
<div className="mt-3 flex justify-end">
<button className="bg-blue-700 text-white px-4 py-2 rounded">Send</button>
</div>
</div>
</section>


{/* FOOTER */}
<footer className="mt-12 text-sm text-gray-500 text-center py-8">
© {new Date().getFullYear()} SBI Life - Demo. This is a template for demo purposes only.
</footer>
</main>
</div>
)

}
    
</body>
</html>
