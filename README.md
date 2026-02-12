# batistuta103
&lt;meta name="description" content="Get the free Batistuta 103 card in eFootball26! Legendary striker stats, tips, and player dashboard for GOJO CLAN fans.">
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js"></script>

<script>
const firebaseConfig = {
  apiKey: "PASTE-YOURS",
  authDomain: "PASTE-YOURS",
  projectId: "PASTE-YOURS"
};

firebase.initializeApp(firebaseConfig);

function loginUser(){
  const email = document.getElementById("email").value;
  const password = document.getElementById("password").value;

  firebase.auth().signInWithEmailAndPassword(email,password)
  .then((userCredential)=>{
    document.getElementById("status").innerText =
      "Logged in: " + userCredential.user.email;
  })
  .catch(()=>{
    firebase.auth().createUserWithEmailAndPassword(email,password);
  });
}
</script>
