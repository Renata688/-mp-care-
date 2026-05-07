# impacare
Te iubesc și vreau să ne împăcăm 
import { useState, useEffect } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion, AnimatePresence } from "framer-motion";

export default function ReconciliationMiniFilm() {
  const [step, setStep] = useState(0);
  const [typedText, setTypedText] = useState("");
  const [finished, setFinished] = useState(false);

  const images = [
    "",
    "/photo2.jpg",
    "/photo3.jpg",
    "/photo4.jpg"
  ];

  const messages = [
    "Hei... știu că între noi au fost lucruri complicate.",
    "Nu sunt aici să pun presiune sau să grăbesc ceva.",
    "Doar am vrut să-ți arăt că încă îmi pasă și îmi pare rău pentru ce a durut.",
    "Dacă vrei, putem vorbi liniștit. Dacă nu, respect asta.",
    "Indiferent ce alegi, îți doresc bine și liniște."
  ];

  // TYPEWRITER EFFECT
  useEffect(() => {
    setTypedText("");
    setFinished(false);

    let i = 0;
    const interval = setInterval(() => {
      setTypedText(messages[step].slice(0, i));
      i++;
      if (i > messages[step].length) {
        clearInterval(interval);
        setFinished(true);
      }
    }, 30);

    return () => clearInterval(interval);
  }, [step]);

  const handleReply = () => {
    // You can replace this with WhatsApp / Instagram link
    window.location.href = "mailto:him@example.com?subject=Hey&body=Hei, am văzut mesajul tău.";
  };

  return (
    <div className="flex items-center justify-center min-h-screen bg-black p-4">

      <audio autoPlay loop>
        <source src="https://cdn.pixabay.com/audio/2022/10/16/audio_7c7a5c5d6b.mp3" type="audio/mpeg" />
      </audio>

      <Card className="w-full max-w-xl text-center bg-black text-white border border-gray-800 shadow-2xl">
        <CardContent className="p-6">

          {/* IMAGE */}
          <div className="mb-5 overflow-hidden rounded-xl">
            <AnimatePresence mode="wait">
              <motion.img
                key={step % images.length}
                src={images[step % images.length]}
                initial={{ opacity: 0, scale: 1.1 }}
                animate={{ opacity: 1, scale: 1 }}
                exit={{ opacity: 0 }}
                transition={{ duration: 1.2 }}
                className="w-full h-64 object-cover"
              />
            </AnimatePresence>
          </div>

          {/* TEXT */}
          <motion.div className="text-lg font-light mb-6 min-h-[80px]">
            {typedText}
          </motion.div>

          {/* BUTTONS */}
          <div className="flex flex-col gap-3">

            {!finished ? (
              step < messages.length - 1 ? (
                <Button onClick={() => setStep(step + 1)}>
                  Continue
                </Button>
              ) : (
                <Button onClick={() => setStep(0)}>
                  Replay
                </Button>
              )
            ) : (
              <motion.div
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                className="flex flex-col gap-3"
              >
                <Button onClick={handleReply} className="bg-white text-black">
                  Reply
                </Button>
                <Button onClick={() => setStep(0)}>
                  Watch again
                </Button>
              </motion.div>
            )}

          </div>

        </CardContent>
      </Card>
    </div>
  );
}
      