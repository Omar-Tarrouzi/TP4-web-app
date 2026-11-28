question : l'app web ne s'aaffiche pas , je rencontre une erreur que je n'ai pas vu précedement , comment y remédier HTTP Status 500 - Internal Server Error
type Exception report

messageInternal Server Error

descriptionThe server encountered an internal error that prevented it from fulfilling this request.

exception

jakarta.servlet.ServletException
root cause

jakarta.enterprise.inject.CreationException
root cause

java.lang.NoClassDefFoundError: Could not initialize class dev.langchain4j.model.embedding.onnx.bgesmallenv15.BgeSmallEnV15EmbeddingModel
root cause

java.lang.ExceptionInInitializerError: Exception java.lang.OutOfMemoryError: Java heap space [in thread "http-thread-pool::http-listener-1(2)"]
note The full stack traces of the exception and its root causes are available in the Payara Server 7.2026.10 logs.




réponse :Dans l’Explorateur Windows, colle ce chemin dans la barre d’adresse :
C:\Users\Mr Tarouzi\OneDrive\Bureau\5IAD G1\MASTER IA2 UNICA\langchain j4\payara7\glassfish\domains\domain1\config

Arrête Payara, puis ouvre domain.xml avec le Bloc-notes ou IntelliJ. Cherche name="server-config" et, dans cette section, remplace -Xmx512m par -Xmx2g. Enregistre et relance Payar
c'était due à un probléme de mémoire avec le parser , pour y remédier j'ai modifier la limite dans domain.xml comme indiquer