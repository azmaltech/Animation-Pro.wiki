// out viewDidload

    // work well
    override func viewDidAppear(_ animated: Bool) {
        UIView.animate(withDuration: 0.7, delay: 1.0, options: .curveEaseOut, animations: {
            var basketTopFrame = self.myView.frame
            basketTopFrame.origin.y -= basketTopFrame.size.height
            
            var basketBottomFrame = self.myView.frame
            basketBottomFrame.origin.y += basketBottomFrame.size.height
            
           self.myView.frame = basketTopFrame
           self.myView2.frame = basketBottomFrame
        }, completion: { finished in
            print("Basket doors opened!")
        })
    }