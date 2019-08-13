# Overview

Rook is a "partnership" card game. The main window is shown below.

![Main Window](https://github.com/nathanesau/RookGame/blob/master/wiki/main_window.PNG)

* The game consists of several rounds.
* Each round there are two teams, competing to win a maximum of 120 points.
* The 120 points come from the following cards:

   * 20 points for the "Rook" (a special wild-card)
   * 10 points for each "14".
   * 10 points for each "10".
   * 5 points for each "5".

* Each round, the four players are dealt 13 cards each and 5 cards are dealt to the "nest".
* After the cards are dealt, there is a "bid" phase.

[[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/bid_dialog.PNG|alt=bidDialog]]

* During the "bid" phase, each player takes turns bidding for the following rights:
   
  * The right to swap up to 5 cards from their hand with the "nest" (to improve their hand).
  * The right to pick a "trump".
     * The trump is the best suit for that round (it beats all other suits).
     * A player would prefer to have as many cards as possible of one suit and pick that suit as trump.

  * The right to pick a "partner" card (who will be on their team for that round).
      * The player would typically pick the "14" of trump as partner (if they don't have that card).
      * The "Rook", a "14" of another suit or a "13" or "12" of trump are other popular partner cards.

* Bids are made in increments of 5, with a minimum initial bid of 40.

  * For example, player 1 bids 40, then player 2 bids 45, then player 3 bids 50, then player 4 bids 55.
  * Then it would be player 1's turn to bid again. Eventually they may win the bid for say, 85.

* There is incentive to win the bid, but only if the bid is not too large.
 
   * The reason is that the player who won the bid (together with their partner) must win as many points as they bid.
   * If they do not win enough points, they will have a negative score that round.
   * For example, if player 1 won the bid for 85 points but their team only got 80 points in the round, they score -80 that round.  

* During the "play" phase, each team competes to win a maximum of 120 points.

   * Some of these points may be in the "middle", depending on which cards the winning "bidder" selected.
   * The player who won the bid starts the "play" phase, by playing a card.
   * Then, the other players each play a card (in order).

     * The other players must follow suit (if they have any cards matching the suit of the first card played, they must play one of those cards).
     * For example, suppose player 1 won the bid. They would start with say, the "11" of black.
     * Then player 2 may play the "12" of black, player 3 may play the "8" of black and player 4 may play the "6" of black.

   * During the "play" phase, it is a mystery at first who the partner is (until they play the "partner" card).
   * The partner may want to "feed" points to their teammate, but this could expose their identify.
   * As you may already be able to tell, there is a lot of strategy involved during the "play" phase.

# Interface

The main game window is shown below:

# Bidding phase

In the bidding phase, each player takes turns bidding for the right to choose cards from the middle, pick the trump and pick a partner to be on their team. The winning "bidder" must win at *least* as many points as their "bid" or else they lose points. Note that the maximum possible bid is 120 points.

For example, let's say Player 1 (Nate) wins the bid for 85 points. 

<br />
