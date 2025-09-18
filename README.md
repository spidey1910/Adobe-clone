# Adobe-clone

 <!DOCTYPE html>
<html>
<head>
    <title>Adobe - Cool Creative Stuff</title>
    <!-- This is a link to Tailwind CSS for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* A little bit of custom style */
        body {
            font-family: sans-serif; /* Using a basic font */
        }
    </style>
</head>
<body class="bg-white">

    <!-- This is the top menu bar -->
    <header class="bg-white border-b sticky top-0">
        <div class="container mx-auto px-4 py-4 flex justify-between items-center">
            
            <!-- Logo and main links -->
            <div class="flex items-center space-x-5">
                <h1 class="text-2xl font-bold text-red-600">Adobe</h1>
                <a href="#" class="text-gray-700 hover:text-blue-500">Creativity & Design</a>
                <a href="#" class="text-gray-700 hover:text-blue-500">PDF</a>
                <a href="#" class="text-gray-700 hover:text-blue-500">Marketing</a>
                <a href="#" class="text-gray-700 hover:text-blue-500">Help</a>
            </div>

            <!-- Sign in button on the right -->
            <div>
                <a href="#" class="font-semibold text-gray-700 border border-gray-400 rounded-full px-4 py-2 hover:bg-gray-200">
                    Sign In
                </a>
            </div>
        </div>
    </header>

    <!-- Main content of the page -->
    <main>
        <!-- This is the big section at the top -->
        <section class="bg-gray-50">
            <div class="container mx-auto px-4 py-20 text-center">
                <h2 class="text-5xl font-bold text-gray-800">Creativity for all.</h2>
                <p class="mt-4 text-lg text-gray-600">We make apps for photos, videos, design, and more.</p>
                <div class="mt-8">
                    <!-- Buttons to see plans -->
                    <a href="#" class="bg-blue-600 text-white font-semibold py-3 px-6 rounded-full">See our Plans</a>
                    <a href="#" class="text-blue-600 font-semibold py-3 px-6 rounded-full border-2 border-blue-600 ml-4">Pick a Plan</a>
                </div>
                <div class="mt-10">
                    <img src="https://placehold.co/600x400/EBF8FF/3182CE?text=Our+Apps" alt="A picture of our apps" class="rounded-lg shadow-xl inline-block">
                </div>
            </div>
        </section>

        <!-- A section for our products -->
        <section class="py-16">
            <div class="container mx-auto px-4">
                <h3 class="text-3xl font-bold text-center text-gray-800">Check Out Our Popular Apps</h3>
                <p class="text-center text-gray-600 mt-2">Here are some of the cool things you can use.</p>
                
                <!-- Grid for the product cards -->
                <div class="flex flex-wrap justify-center gap-8 mt-12">
                    <!-- Product Card 1: Photoshop -->
                    <div class="bg-white rounded-lg shadow-md w-72">
                        <img src="https://placehold.co/400x250/C6F6D5/2F855A?text=Photoshop" alt="Photoshop" class="w-full h-48 object-cover">
                        <div class="p-5">
                            <h4 class="text-xl font-bold text-gray-800">Photoshop</h4>
                            <p class="text-gray-600 mt-2">The best app for editing photos and making cool art.</p>
                            <a href="#" class="text-blue-600 font-semibold mt-4 inline-block">Learn more</a>
                        </div>
                    </div>
                    <!-- Product Card 2: Illustrator -->
                    <div class="bg-white rounded-lg shadow-md w-72">
                        <img src="https://placehold.co/400x250/BEE3F8/2B6CB0?text=Illustrator" alt="Illustrator" class="w-full h-48 object-cover">
                        <div class="p-5">
                            <h4 class="text-xl font-bold text-gray-800">Illustrator</h4>
                            <p class="text-gray-600 mt-2">For making logos and drawings that can be any size.</p>
                            <a href="#" class="text-blue-600 font-semibold mt-4 inline-block">Learn more</a>
                        </div>
                    </div>
                    <!-- Product Card 3: Premiere Pro -->
                    <div class="bg-white rounded-lg shadow-md w-72">
                        <img src="https://placehold.co/400x250/FED7E2/97266D?text=Premiere+Pro" alt="Premiere Pro" class="w-full h-48 object-cover">
                        <div class="p-5">
                            <h4 class="text-xl font-bold text-gray-800">Premiere Pro</h4>
                            <p class="text-gray-600 mt-2">For editing your videos like the professionals do.</p>
                            <a href="#" class="text-blue-600 font-semibold mt-4 inline-block">Learn more</a>
                        </div>
                    </div>
                    <!-- Product Card 4: Acrobat Pro -->
                    <div class="bg-white rounded-lg shadow-md w-72">
                        <img src="https://placehold.co/400x250/FEEBC8/975A16?text=Acrobat+Pro" alt="Acrobat Pro" class="w-full h-48 object-cover">
                        <div class="p-5">
                            <h4 class="text-xl font-bold text-gray-800">Acrobat Pro</h4>
                            <p class="text-gray-600 mt-2">The best way to handle all of your PDF files.</p>
                            <a href="#" class="text-blue-600 font-semibold mt-4 inline-block">Learn more</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Another section for business stuff -->
        <section class="bg-gray-100 py-16">
            <div class="container mx-auto px-4 text-center">
                <img src="https://placehold.co/600x400/D6BCFA/553C9A?text=Business+Team" alt="A team working" class="rounded-lg shadow-lg inline-block">
                <div class="mt-8">
                    <h3 class="text-3xl font-bold text-gray-800">Creative Cloud for your Business.</h3>
                    <p class="mt-4 text-lg text-gray-600">Get our apps for your whole team and manage them easily.</p>
                    <div class="mt-6">
                        <a href="#" class="bg-blue-600 text-white font-semibold py-3 px-6 rounded-full">View Business Plans</a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Page Footer -->
    <footer class="border-t mt-10 py-8">
        <div class="container mx-auto px-4 text-center text-sm text-gray-500">
            <p>&copy; 2024 Adobe. All rights reserved.</p>
            <div class="space-x-4 mt-2">
                <a href="#" class="hover:underline">Privacy</a>
                <a href="#" class="hover:underline">Terms of Use</a>
                <a href="#" class="hover:underline">Cookie preferences</a>
            </div>
        </div>
    </footer>

</body>
</html>
