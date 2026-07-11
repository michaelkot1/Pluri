# Agent Directive: Onboarding Flow & WorkoutX Integration with Supabase

You are an expert iOS developer and Full-Stack Engineer. Your task is to implement the onboarding flow, Supabase database schema, and WorkoutX API integration for a highly personalized fitness app.

## 1. System Architecture & Data Flow

1. **User Onboarding:** iOS App collects responses to the 9 onboarding questions.
2. **User Profile Creation:** Save user metrics, goals, and available equipment to Supabase (`profiles` and `user_equipment`).
3. **Plan Generation (WorkoutX):** Pass the processed user profile to the WorkoutX API to generate a tailored X-week workout plan.
4. **Local Caching:** Save the generated workout plan, routines, and exercises into Supabase for instant retrieval and easy user modifications.

---

## 2. Supabase Database Schema

Implement the following relational schema to manage users, track equipment availability, and cache the WorkoutX data structures.

## 3. Onboarding Questions For Users

1. What’s your goal?
Build Muscle
Build Strength
Get in Shape
Overall Fitness
Get Lean
Lose Weight

2. How long have you been weight training?
Not yet
1–6 months
6–12 months
1–2 years
2+ years

3. Do you weight train regularly?
I’ve never done weight training before
I tend to go on and off
I train regularly these days
I used to — I’m coming back after a long break

4. Where do you workout?
Commercial Gym
Home Gym
Small Gym
Bodyweight

5. What equipment is available to you?
Equipment Avaliable from WorkoutX.
[
  "Assisted",
  "Assisted (towel)",
  "Band",
  "Barbell",
  "Body Weight",
  "Body Weight (with Resistance Band)",
  "Bosu Ball",
  "Cable",
  "Dumbbell",
  "Dumbbell (used As Handles For Deeper Range)",
  "Dumbbell, Exercise Ball",
  "Dumbbell, Exercise Ball, Tennis Ball",
  "Elliptical Machine",
  "Ez Barbell",
  "Ez Barbell, Exercise Ball",
  "Hammer",
  "Kettlebell",
  "Leverage Machine",
  "Medicine Ball",
  "Olympic Barbell",
  "Resistance Band",
  "Roller",
  "Rope",
  "Skierg Machine",
  "Sled Machine",
  "Smith Machine",
  "Stability Ball",
  "Stationary Bike",
  "Stepmill Machine",
  "Tire",
  "Trap Bar",
  "Upper Body Ergometer",
  "Weighted",
  "Wheel Roller"
]

6. How often would you like to workout?
(Default: Mon / Wed / Fri; user can pick any days)
Min Days: 2
Max Days: 6

7. Scheduled or flexible workout schedule?
(Suggest 6 weeks; min 3, max 12)

8. How much time would you like to devote to yourself eachtime you workout?
30min
45min
1hr
1hr15min
1hr30min
9. Age, gender, height, weight
10. When do you want to start?
Today
Tomorrow
Choose a date