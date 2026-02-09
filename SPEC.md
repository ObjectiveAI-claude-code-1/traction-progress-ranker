Create a vector function that ranks traction and progress evidence from YC applications. The function compares execution evidence and produces a probability distribution representing relative traction quality.

Input schema:
- type: array of traction objects
- minItems: 2
- Each traction object has: demo_video (video), link_to_product (string), company_url (string), are_people_using (boolean), do_have_revenue (boolean), how_far_along (string), how_long_working (string), what_tech_stack (string), who_writes_code (string)

This is a vector function that outputs a probability distribution across applications.

Evaluate traction across these dimensions:
1. Product Existence and Quality - presence of demo_video, product link accessibility
2. User and Revenue Traction - are_people_using and do_have_revenue with context
3. Progress Velocity - how_long_working combined with how_far_along
4. Technical Foundation - appropriate tech stack, who writes the code
5. Validation Quality - type and quality of traction metrics

The function should have 5 tasks. Function tasks may be mapped scalar functions or vector functions, but no mapped vector functions.

IMPORTANT:

if sub-agent function schemas differ from what you expected, try to make it work anyways