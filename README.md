<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Togonye Secondary School | Management System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        .bg-difathas-green { background-color: #1E5128; }
        .text-difathas-gold { color: #D4AF37; }
        .border-difathas-gold { border-color: #D4AF37; }
    </style>
</head>
<body class="bg-gray-50 font-sans">

    <div class="flex h-screen overflow-hidden">
        <aside class="w-64 bg-difathas-green text-white hidden md:flex flex-col">
            <div class="p-6 text-center border-b border-green-800">
                <div class="w-16 h-16 bg-white rounded-full mx-auto mb-2 flex items-center justify-center">
                    <span class="text-difathas-green font-bold text-xl">DHS</span>
                </div>
                <h1 class="font-bold text-lg tracking-wide">DIFATHAS HIGH</h1>
                <p class="text-xs text-difathas-gold italic">"Excellence in Service"</p>
            </div>
            
            <nav class="flex-1 px-4 py-6 space-y-2">
                <a href="#" class="flex items-center p-3 bg-white bg-opacity-10 rounded-lg">
                    <i class="fas fa-th-large mr-3"></i> Dashboard
                </a>
                <a href="#" class="flex items-center p-3 hover:bg-white hover:bg-opacity-5 rounded-lg transition">
                    <i class="fas fa-calendar-alt mr-3"></i> Timetable
                </a>
                <a href="#" class="flex items-center p-3 hover:bg-white hover:bg-opacity-5 rounded-lg transition">
                    <i class="fas fa-user-graduate mr-3"></i> Students
                </a>
                <a href="#" class="flex items-center p-3 hover:bg-white hover:bg-opacity-5 rounded-lg transition">
                    <i class="fas fa-file-invoice mr-3"></i> Exams & Grading
                </a>
                <a href="#" class="flex items-center p-3 hover:bg-white hover:bg-opacity-5 rounded-lg transition">
                    <i class="fas fa-bullhorn mr-3"></i> Announcements
                </a>
            </nav>

            <div class="p-4 border-t border-green-800">
                <button class="w-full flex items-center p-3 text-red-300 hover:text-red-500">
                    <i class="fas fa-sign-out-alt mr-3"></i> Logout
                </button>
            </div>
        </aside>

        <main class="flex-1 overflow-y-auto">
            <header class="bg-white shadow-sm p-4 flex justify-between items-center px-8">
                <h2 class="text-xl font-semibold text-gray-700">Teacher Portal - Term 1, 2026</h2>
                <div class="flex items-center space-x-4">
                    <div class="text-right hidden sm:block">
                        <p class="text-sm font-bold">Mwalimu Kamau</p>
                        <p class="text-xs text-gray-500">Dept: Mathematics</p>
                    </div>
                    <img src="https://ui-avatars.com/api/?name=Mwalimu+Kamau&background=D4AF37&color=fff" class="w-10 h-10 rounded-full border border-gray-200">
                </div>
            </header>

            <div class="p-8">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-xl shadow-sm border-l-4 border-difathas-green">
                        <p class="text-sm text-gray-500 uppercase font-bold">Today's Lessons</p>
                        <h3 class="text-2xl font-bold">4 Classes</h3>
                        <p class="text-xs text-green-600 mt-2"><i class="fas fa-clock"></i> Next: Form 4 North (10:30 AM)</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-sm border-l-4 border-difathas-gold">
                        <p class="text-sm text-gray-500 uppercase font-bold">Avg. Attendance</p>
                        <h3 class="text-2xl font-bold">94%</h3>
                        <p class="text-xs text-gray-400 mt-2">Term 1 Performance</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-sm border-l-4 border-blue-500">
                        <p class="text-sm text-gray-500 uppercase font-bold">Pending Marks</p>
                        <h3 class="text-2xl font-bold">12 Scripts</h3>
                        <p class="text-xs text-blue-600 mt-2">Opener Exams 2026</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <div class="bg-white rounded-xl shadow-sm p-6">
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="font-bold text-gray-700 underline decoration-difathas-gold decoration-2">Today's Schedule</h3>
                            <button class="text-sm text-difathas-green font-bold">View Full Timetable</button>
                        </div>
                        <ul class="space-y-4">
                            <li class="flex items-center p-3 bg-gray-50 rounded-lg">
                                <span class="w-20 text-xs font-bold text-gray-400">08:00 AM</span>
                                <div class="ml-4">
                                    <p class="font-bold text-sm text-gray-800">Mathematics</p>
                                    <p class="text-xs text-gray-500">Form 3 West | Room 12</p>
                                </div>
                            </li>
                            <li class="flex items-center p-3 bg-green-50 rounded-lg border border-green-100">
                                <span class="w-20 text-xs font-bold text-difathas-green">10:30 AM</span>
                                <div class="ml-4">
                                    <p class="font-bold text-sm text-gray-800">Mathematics (Double)</p>
                                    <p class="text-xs text-gray-500">Form 4 North | Lab A</p>
                                </div>
                                <span class="ml-auto bg-difathas-green text-white text-[10px] px-2 py-1 rounded">ONGOING</span>
                            </li>
                        </ul>
                    </div>

                    <div class="bg-white rounded-xl shadow-sm p-6">
                        <h3 class="font-bold text-gray-700 mb-4">School Notices</h3>
                        <div class="space-y-4">
                            <div class="border-b pb-3">
                                <p class="text-xs font-bold text-difathas-gold uppercase">Admin • Mar 30, 2026</p>
                                <p class="text-sm font-medium">Staff meeting in the boardroom at 4:30 PM regarding KCSE prep.</p>
                            </div>
                            <div class="border-b pb-3">
                                <p class="text-xs font-bold text-difathas-gold uppercase">Sports • Mar 28, 2026</p>
                                <p class="text-sm font-medium">Inter-school games in Difathas Town rescheduled to Friday.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

</body>
</html>
