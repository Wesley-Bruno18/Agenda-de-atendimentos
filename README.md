# Agenda-de-atendimentos
if (isset($_GET['excluir'])) {     $id = intval($_GET['excluir']);      $stmt = $mysqli->prepare("DELETE FROM servicos WHERE id = ?");     $stmt->bind_param("i", $id);     $stmt->execute();      header('Location: servicos.php');     exit; }
