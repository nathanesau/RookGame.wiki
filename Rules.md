# Overview

Rook is a "partnership" card game. The main window is shown below.

![Main Window](https://github.com/nathanesau/RookGame/blob/master/wiki/main_window.PNG)

* The game consists of several rounds.
* Each round there are two teams, competing to win a maximum of 120 points.
* The 120 points come from the following cards:

   1. 20 points for the "Rook" (a special wild-card)
   2. 10 points for each "14".
   3. 10 points for each "10".
   4. 5 points for each "5".

* Each round, the four players are dealt 13 cards each and 5 cards are dealt to the "nest".

  [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/player_one_cards.PNG|alt=playerOneCards]]

* After the cards are dealt, there is a "bid" phase.

  [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/bid_dialog.PNG|alt=bidDialog]]

* During the "bid" phase, each player takes turns bidding for the following rights:
   
  [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/middle_dialog.PNG|alt=middleDialog]]

  1. The right to swap up to 5 cards from their hand with the "nest" (to improve their hand).

    [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/nest_dialog.PNG|alt=nestDialog]]

  2. The right to pick a "trump".
 
     [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/trump_dialog.PNG|alt=trumpDialog]]

     * The trump is the best suit for that round (it beats all other suits).
     * A player would prefer to have as many cards as possible of one suit and pick that suit as trump.

  3. The right to pick a "partner" card (who will be on their team for that round).

     [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/partner_dialog.PNG|alt=partnerDialog]]

      * The player would typically pick the "14" of trump as partner (if they don't have that card).
      * The "Rook", a "14" of another suit or a "13" or "12" of trump are other popular partner cards.

* Bids are made in increments of 5, with a minimum initial bid of 40.

  * For example, player 1 bids 40, then player 2 bids 45, then player 3 bids 50, then player 4 bids 55.
  * Then it would be player 1's turn to bid again. Eventually they may win the bid for say, 85.

* There is incentive to win the bid, but only if the bid is not too large.
 
   * The reason is that the player who won the bid (together with their partner) must win as many points as they bid.
   * If they do not win enough points, they will have a negative score that round.
   * For example, if player 1 won the bid for 85 points but their team only got 80 points in the round, they score -85 that round.  

* During the "play" phase, each team competes to win a maximum of 120 points.

   [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/play_phase.PNG|alt=playPhase]]

   * Some of these points may be in the "middle", depending on which cards the winning "bidder" selected.
   * The player who won the bid starts the "play" phase, by playing a card.
   * Then, the other players each play a card (in order).

     * The other players must follow suit (if they have any cards matching the suit of the first card played, they must play one of those cards).
     * For example, suppose player 1 won the bid. They would start with say, the "8" of yellow.
     * Then player 2 may play the "14" of yellow, player 3 may play the "13" of yellow and player 4 may play the "9" of yellow.

       [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/hand_result.PNG|alt=handResult]]

   * During the "play" phase, it is a mystery at first who the partner is (until they play the "partner" card).
   * The partner may want to "feed" points to their teammate, but this could expose their identity like below.

      [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/partner_result.PNG|alt=partnerResult]]
   
   * As you may already be able to tell, there is a lot of strategy involved during the "play" phase.

* At the end of the round, the scores will be displayed.

  [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/scores_result.PNG|alt=scoresResult]]

* The scores can be viewed at any time from the "Game" menu in the menu bar.

  [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/score_history.PNG|alt=scoreHistory]]

* Games can be saved using the "Save game" option in the menu bar or game menu. Doing so will bring up a file select screen:

  [[https://raw.githubusercontent.com/nathanesau/RookGame/master/wiki/file_select_dialog.PNG|alt=fileSelectDialog]]
