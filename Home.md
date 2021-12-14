# Speditions Manager

Welcome to the SpeditionsManager wiki!

This is a project I made to pass the Object Orient Programming exam at the university.<br>
I was asked to write a **Java** project using **Java Swing** for the UI<br><br>

I was asked to create a [**login page**](ManagingLogin) in which you could choose between [_admin login_](AuthenticatedAdmin) and [_customer login_](AuthenticatedCustomer) <br>
Client can create new [_expeditions_](Expeditions) and ask for a _refund_ in case of _failed insured expeditions_.<br>
Admin can see _every expedition_ and _delete_ them in case the've reached a _Final state_.<br>
While Admin is logged in a [**thread**](StateChangerThread) randomly changes the _state of the expeditions_ till they reach a final one.