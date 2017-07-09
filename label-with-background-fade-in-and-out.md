// out viewdidload
 let myLabel = UILabel()


// in viewdidload

 myLabel.frame = CGRect(x: 50, y: 50, width: self.view.frame.width - 100, height: 100)
        myLabel.text = "whiteBazar"
        myLabel.backgroundColor = .green
        view.addSubview(myLabel)
        
        // Fade out to set the text
        UIView.animate(withDuration: 1.0, delay: 0.0, options: UIViewAnimationOptions.curveEaseOut, animations: {
            self.myLabel.alpha = 0.0
        }, completion: {
            (finished: Bool) -> Void in
            
            //Once the label is completely invisible, set the text and fade it back in
           self.myLabel.text = "Bird Type: Swift"
            
            // Fade in
//            UIView.animate(withDuration: 1.0, delay: 0.0, options: UIViewAnimationOptions.curveEaseIn, animations: {
//                self.myLabel.alpha = 1.0
//            }, completion: nil)
        })