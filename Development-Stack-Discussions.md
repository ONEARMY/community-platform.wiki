# Component Styling
We initially started using the material-ui components library with a mix of inline styles and scss for customisation. We were aware that this wouldn’t be a good long-term solution once we wanted to employ a more consistent site-wide branding and more shared components so have started a transition to styled components. 

We suggest all devs should look to use styled components within their code, providing suggestions/additions to the existing component building blocks (found in src/components) as they go. It has also been suggestion that ‘styled systems’ builds well on this, and so a discussion is open on #237.

# Backend Database
Firebase has been the backend of choice since the start of dev as it enabled us to get up and moving very quickly. Firestore is their preferred database (realtime more expensive/less flexible unless streaming large numbers of records). 

# Backend Functions

