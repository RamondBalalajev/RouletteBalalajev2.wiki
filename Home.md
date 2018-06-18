


 //sellepärast ,et "wheel-l" on 36 sektorit (iga üks 9.72 kraadi)

    private static final float FACTOR = 4.86f;


//selle komandiga saab seadistada nuppu,rattast

        button = (Button) findViewById(R.id.button);
        textView = (TextView) findViewById(R.id.textView);
        iv_wheel = (ImageView) findViewById(R.id.ic_wheel);


//annab suvalise numbri roulettei peal

        r = new Random();


// see paneb rouletti keerlema ja ta keerleb seda iga kord suvaliselt

        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                degree_old = degree % 360;
                degree = r.nextInt(3600) + 720;
                RotateAnimation rotate = new RotateAnimation(degree_old, degree,
                        RotateAnimation.RELATIVE_TO_SELF, 0.5f, RotateAnimation.RELATIVE_TO_SELF, 0.5f);
                rotate.setDuration(3600);
                rotate.setFillAfter(true);
                rotate.setInterpolator(new DecelerateInterpolator());
                rotate.setAnimationListener(new Animation.AnimationListener() {
                    @Override
                    public void onAnimationStart(Animation animation) {
                        textView.setText("");
                    }

                    @Override
                    public void onAnimationEnd(Animation animation) {
                        textView.setText(currentnumber(360 - (degree % 360)));
                    }

                    @Override
                    public void onAnimationRepeat(Animation animation) {

                    }
                });

                iv_wheel.startAnimation(rotate);



//tegin seda iga numbriga et üleval näitaks mis nuber välja kukkus

    private String currentnumber(int degrees){
        String text = "";

        if (degrees >= (FACTOR * 1) && degrees < (FACTOR * 3)){
            text = "32 red";