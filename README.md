# vertigo-exe.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ashwath Santhanakrishnan - LinkedIn Style Profile</title>
    <!-- This is the head section where we set up the page title and basic metadata -->
    <style>
        /* Import a modern font from Google Fonts for a clean look */
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

        /* Set the overall body styles: lighter pink background for aesthetic appeal, modern font, and some padding */
        body {
            font-family: 'Roboto', sans-serif; /* Modern font */
            background-color: #FFF5F7; /* Very light pink background for a soft, pleasing look */
            color: #333; /* Dark text for readability */
            margin: 0;
            padding: 20px;
            line-height: 1.6; /* Good line spacing */
        }

        /* Container to center the content and limit width, with improved spacing */
        .container {
            max-width: 800px; /* Limit width for better readability */
            margin: 0 auto; /* Center the container */
            padding: 20px;
        }

        /* Top profile section: flexbox for photo and info side by side, with enhanced hover animation */
        .profile-top {
            background-color: white; /* White background */
            border-radius: 12px; /* Rounded corners */
            padding: 30px; /* Padding inside */
            margin-bottom: 30px; /* Space below */
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); /* Subtle shadow */
            display: flex; /* Flexbox for layout */
            align-items: center; /* Center items vertically */
            gap: 20px; /* Space between photo and text */
            transition: box-shadow 0.3s ease, transform 0.3s ease; /* Smooth hover animation */
        }

        .profile-top:hover {
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15); /* Deeper shadow on hover */
            transform: translateY(-2px); /* Slight lift effect */
        }

        /* Profile photo: circular and sized */
        .profile-photo {
            width: 120px; /* Size of photo */
            height: 120px; /* Size of photo */
            border-radius: 50%; /* Make it circular */
            object-fit: cover; /* Ensure image fits nicely */
            border: 3px solid #FFB7C5; /* Sakura pink border */
        }

        /* Profile info: name and headline */
        .profile-info h1 {
            font-size: 2.5em; /* Large name */
            margin: 0;
            color: #FFB7C5; /* Sakura pink color for name */
        }

        .profile-info p {
            font-size: 1.3em; /* Headline size */
            color: #666; /* Subtle color */
            margin: 5px 0 0 0;
        }

        /* Section styles: make each section look like a neat card with enhanced hover animations */
        section {
            background-color: white; /* White background for cards */
            border: 1px solid #e0e0e0; /* Light border */
            border-radius: 12px; /* Rounded corners */
            padding: 25px; /* Space inside the card */
            margin-bottom: 25px; /* Space between sections */
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); /* Subtle shadow for depth */
            transition: box-shadow 0.3s ease, transform 0.3s ease, border-color 0.3s ease; /* Smooth hover animation */
        }

        section:hover {
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15); /* Deeper shadow on hover */
            transform: scale(1.02); /* Slight scale up for animation */
            border-color: #FFB7C5; /* Pink border on hover for highlight */
        }

        /* Highlight section headings with sakura pink, make them clearer */
        section h2 {
            color: #FFB7C5; /* Sakura pink color */
            font-size: 1.6em; /* Larger heading size */
            font-weight: 700; /* Bolder font */
            margin-top: 0; /* No top margin */
            margin-bottom: 20px; /* Space below heading */
            border-bottom: 3px solid #FFB7C5; /* Thicker pink underline */
            padding-bottom: 8px; /* Space for underline */
        }

        /* About Me paragraph styles with hover effect */
        #about p {
            margin: 0; /* Remove default margins */
            transition: color 0.3s ease; /* Smooth color change on hover */
        }

        #about p:hover {
            color: #FFB7C5; /* Change to pink on hover for emphasis */
        }

        /* Achievements section: highlight list items better */
        #achievements ul {
            list-style-type: none; /* Remove bullets */
            padding-left: 0; /* No indent */
        }

        #achievements li {
            background-color: #f9f9f9; /* Light background for each achievement */
            border-left: 4px solid #FFB7C5; /* Pink left border for highlight */
            padding: 15px; /* Padding inside */
            margin-bottom: 15px; /* Space between items */
            border-radius: 6px; /* Rounded corners */
            font-weight: 500; /* Slightly bold */
        }

        /* Skills section: display as small boxes or tags */
        #skills {
            /* No ul here, we'll use a flex container */
        }

        .skills-container {
            display: flex; /* Use flexbox for layout */
            flex-wrap: wrap; /* Wrap to next line if needed */
            gap: 10px; /* Space between tags */
        }

        .skill-tag {
            background-color: #FFB7C5; /* Sakura pink background */
            color: white; /* White text */
            padding: 8px 12px; /* Padding inside tag */
            border-radius: 20px; /* Rounded tag shape */
            font-size: 0.9em; /* Smaller font */
            font-weight: 500; /* Medium weight */
            transition: background-color 0.3s ease; /* Smooth hover effect */
        }

        .skill-tag:hover {
            background-color: #e0a0b0; /* Darker pink on hover */
        }

        /* Aspirations section: paragraph with hover effect for interactivity */
        #aspirations p {
            margin: 0; /* Remove default margins */
            transition: color 0.3s ease; /* Smooth color change on hover */
        }

        #aspirations p:hover {
            color: #FFB7C5; /* Change to pink on hover for emphasis */
        }

        /* Responsive design for mobile screens */
        @media (max-width: 768px) {
            .container {
                padding: 10px; /* Less padding on mobile */
            }

            .profile-top {
                flex-direction: column; /* Stack photo and info vertically on mobile */
                text-align: center; /* Center text on mobile */
                padding: 20px; /* Less padding */
            }

            .profile-photo {
                width: 100px; /* Smaller photo on mobile */
                height: 100px;
            }

            .profile-info h1 {
                font-size: 2em; /* Smaller name on mobile */
            }

            .profile-info p {
                font-size: 1.1em; /* Smaller headline */
            }

            section {
                padding: 20px; /* Less padding in sections */
            }

            .skills-container {
                justify-content: center; /* Center skills tags */
            }
        }
    </style>
</head>
<body>
    <!-- Wrap all content in a container div to center it -->
    <div class="container">
        <!-- Top profile section with photo and info -->
        <div class="profile-top">
            <img src="profile.jpg" alt="Profile Photo" class="profile-photo">
            <div class="profile-info">
                <h1>Ashwath Santhanakrishnan</h1>
                <p>Passionate Athlete, Musician, and Student</p>
            </div>
        </div>

        <!-- About Me section -->
        <section id="about">
            <h2>About Me</h2>
            <p>Hello! I'm Ashwath Santhanakrishnan, a dedicated student with a love for learning Biology as i am VERY interested in it and a freak passion for sports. In my free time, I enjoy playing volleyball competitively, drawing, and playing piano as well as researching on random gigs i find on Biology. These hobbies help me stay active and express my artistic side as well as my love for Medicine</p>
        </section>

        <!-- Achievements section -->
        <section id="achievements">
            <h2>Achievements</h2>
            <ul>
                <li>TRINITY College London Classical Jazz & Rock Piano Grades: Initial, 1, 2, 3, and 4 distinction holder</li>
                <li>TRINITY College London for Performing Arts Grade 5 With Merit Grade</li>
                <li>DoFE Level Bronze awardee</li>
            </ul>
        </section>

        <!-- Skills section -->
        <section id="skills">
            <h2>Skills</h2>
            <div class="skills-container">
                <span class="skill-tag">Playing Piano</span>
                <span class="skill-tag">Volleyball enthusiast</span>
                <span class="skill-tag">Drawing</span>
                <span class="skill-tag">Teamwork</span>
            </div>
        </section>

        <!-- Aspirations section -->
        <section id="aspirations">
            <h2>Aspirations</h2>
            <p>I aspire to be a Professional in the Medicine Field while also playing as a Volleyball athlete. I want to pursue my Passion for my sport and my love for Biology and I hope I will achieve this in the near future!</p>
        </section>
    </div>
</body>
</html>
